---
title: "ブラウザだけで、canvasからMP4動画を書き出す"
emoji: "🎬"
type: "tech"
topics: ["javascript", "canvas", "mediarecorder", "個人開発", "webapi"]
published: false
---

## はじめに

個人で作っているWebゲーム「[PHOTO POWER](https://photopower.jp)」に、診断結果をTikTokやリール向けの縦長動画（9:16）にして保存する機能を入れました。

このサイトは「写真をサーバーに送らない」ことを決めて作っているので（[前回の記事](https://zenn.dev/photopower/articles/photopower-no-upload-webgame)）、動画もサーバーでは作れません。そこで、**canvasに描いた画像を、ブラウザの中だけでMP4にする**ことにしました。

使ったのはブラウザに最初から入っている `canvas.captureStream()` と `MediaRecorder` だけで、ライブラリは入れていません。この記事では、その仕組みと、実際に作ってみて引っかかったところをまとめます。

## 全体の流れ

やっていることは、次の4つだけです。

1. 動画に入れるスライド（1080×1920の画像）を、先にcanvasで全部作っておく
2. 動画用のcanvasを1枚用意し、時間に合わせてスライドを描き替える
3. そのcanvasを `captureStream()` で「映像」にして、`MediaRecorder` で録画する
4. 録画が終わったらBlobにまとめて、保存・共有する

つまり「動画ファイルを組み立てる」のではなく、**canvasで紙芝居を再生して、それを画面録画している**イメージです。

## 1. 使える形式を選ぶ

まず、そのブラウザがどの形式で録画できるかを調べます。MP4（H.264）が使えればMP4、だめならWebMにします。

```js
function pickMime() {
  if (!window.MediaRecorder || !MediaRecorder.isTypeSupported) return null;
  const list = [
    'video/mp4;codecs=avc1.42E01E', // H.264 Baseline
    'video/mp4;codecs=avc1',
    'video/mp4',
    'video/webm;codecs=vp9',
    'video/webm;codecs=vp8',
    'video/webm',
  ];
  return list.find(m => MediaRecorder.isTypeSupported(m)) || null;
}
```

TikTokやインスタ、iPhoneの写真アプリで扱いやすいのはMP4なので、MP4を先に試しています。どれも使えないブラウザでは、ボタンを押したときに「このブラウザでは動画を作れません」と出すだけにしました。

## 2. スライドを時間で描き替える

動画用のcanvasを1枚作り、「今が何ミリ秒目か」を渡すと、その瞬間の絵を描く関数を用意します。

```js
const V = document.createElement('canvas');
V.width = 1080; V.height = 1920;
const x = V.getContext('2d');

// slides: 事前に作った1080×1920のcanvasの配列
// starts: 各スライドの開始時刻（ミリ秒）
function frame(ms) {
  let i = starts.length - 1;
  while (i > 0 && ms < starts[i]) i--;
  const u = ms - starts[i], FADE = 350;

  x.globalAlpha = 1;
  x.fillStyle = '#0b1724';
  x.fillRect(0, 0, 1080, 1920);

  const draw = (k, a, z) => {
    x.globalAlpha = a;
    const w = 1080 * z, h = 1920 * z;
    x.drawImage(slides[k], (1080 - w) / 2, (1920 - h) / 2, w, h);
  };

  if (i > 0 && u < FADE) {
    draw(i - 1, 1, 1);                          // 前のスライド
    draw(i, u / FADE, 0.96 + 0.04 * u / FADE);  // 次のスライドを少し拡大しながら重ねる
  } else {
    draw(i, 1, 1);
  }
  x.globalAlpha = 1;
}
```

スライドの切り替えでは、0.35秒かけて次の画像を重ねています。少しだけ拡大しながら出すと、ただのフェードより動きが出ます。

スライドごとの表示時間は、表紙と最後は長め、それ以外は同じ長さにしました。「15秒」「30秒」を選んだときは、合計がその長さになるように割り振っています。

## 3. 録画する

ここが本題です。canvasを `captureStream(30)` で30fpsの映像にして、`MediaRecorder` に渡します。

```js
frame(0); // 録画の前に1枚目を描いておく
const stream = V.captureStream(30);
const rec = new MediaRecorder(stream, {
  mimeType: mime,
  videoBitsPerSecond: 6_000_000,
});
const chunks = [];
rec.ondataavailable = e => { if (e.data && e.data.size) chunks.push(e.data); };
const done = new Promise(ok => { rec.onstop = ok; });

rec.start(250); // 250ミリ秒ごとにデータを受け取る
const t0 = performance.now();

await new Promise(ok => {
  const step = () => {
    const ms = performance.now() - t0;
    frame(Math.min(ms, total - 1));
    if (ms >= total + 150) return ok();
    requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
});

rec.stop();
await done;
stream.getTracks().forEach(t => t.stop());

const type = mime.split(';')[0];
const blob = new Blob(chunks, { type });
```

ポイントは3つです。

- **録画を始める前に1枚目を描いておく。** 何も描いていない状態のcanvasが、動画の最初のフレームとして入らないようにするためです。
- **時間は `performance.now()` で測る。** フレームの数で数えると、端末が重くてフレームが落ちたときに、動画全体が長くなったり短くなったりします。実際の経過時間で「今どのスライドか」を決めれば、多少カクついても長さはずれません。
- **最後に少し余分に回す。** 最後のスライドが一瞬で切れないよう、150ミリ秒だけ長めに回してから止めています。

ビットレートは6Mbpsにしました。文字の多い画像なので、低すぎると文字がにじみます。

## 引っかかったところ

### 録画は「実時間」かかる

この方法は画面録画と同じなので、**20秒の動画を作るには20秒かかります。** 早送りで作ることはできません。

待っている間は、ボタンに「動画を作成中… 16秒（画面を閉じずにお待ちください）」と残り秒数を出すようにしました。2コアのクラウド環境で測ると、15.7秒の動画を作るのに16.3秒で、ほぼ動画の長さどおりでした。

### 画面を閉じると止まる

`requestAnimationFrame` は、タブが裏に回ると止まったり遅くなったりします。録画の途中で別のアプリに切り替えると、そこで絵が止まった動画になります。これはブラウザの仕組みなので、画面に「閉じずにお待ちください」と書いて、待ってもらうことにしました。

### iPhoneでは「保存」で写真アプリに入らない

いちばん困ったのがここです。作ったMP4を、`<a download>` を使ったふつうのダウンロードで保存すると、iPhoneのSafariでは**「写真」アプリではなく「ファイル」アプリに入ります。** TikTokやインスタは写真アプリから選ぶ人が多いので、「保存したのに見つからない」となってしまいます。

そこで、スマホで共有メニューが使える端末では、保存ボタンで **Web Share API の共有メニューを開く** ようにしました。

```js
function phoneShare() {
  try {
    return matchMedia('(pointer:coarse)').matches
      && !!navigator.canShare
      && navigator.canShare({ files: [new File([new Blob(['x'], { type: 'image/png' })], 't.png', { type: 'image/png' })] });
  } catch (e) { return false; }
}

function save(blob, name) {
  if (phoneShare()) {
    const f = new File([blob], name, { type: blob.type });
    if (navigator.canShare({ files: [f] })) {
      navigator.share({ files: [f] }).catch(e => {
        if (e && e.name !== 'AbortError') download(blob, name); // 開けなかったらダウンロードに切り替える
      });
      return;
    }
  }
  download(blob, name); // PCはこれまでどおりダウンロード
}
```

共有メニューの「ビデオを保存」（画像なら「画像を保存」）を選ぶと、写真アプリに入ります。同じメニューからそのままXやLINEにも送れるので、スマホでは「保存」と「SNSに投稿」のボタンを1つにまとめました。

1つ注意があって、**`navigator.share()` は、ボタンを押したその流れの中で呼ばないと開きません。** 最初は、ボタンを押してから `await` でファイルを作り直していたので、iPhoneでは押しても何も起きませんでした。ファイルは先に作っておき、クリックされたらすぐ `share()` を呼ぶ形にして直りました。

## まとめ

- `canvas.captureStream()` と `MediaRecorder` だけで、サーバーを使わずにMP4を作れる
- 録画は実時間かかるので、残り秒数を見せて待ってもらう
- 時間は `performance.now()` で測ると、端末が重くても長さがずれない
- iPhoneで写真アプリに保存してもらうには、ダウンロードではなく共有メニューを使う

写真を一度も外に出さずに、診断から動画の書き出しまでブラウザの中だけで終わるようになりました。よければ [photopower.jp](https://photopower.jp) で、「好きな数字を選んで」画像を作ってから動画にしてみてください。
