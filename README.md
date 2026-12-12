# 眉ガイド

スマホの内カメに顔を映すと、眉の形のガイド線を重ねて出し続けるWebページ。
映像は端末の中だけで処理し、どこにも送らない。

- 眉頭：小鼻の真上（目頭の上にも切りかえ可）
- 眉山：小鼻と黒目の外側を結んだ線の先
- 眉尻：小鼻と目尻を結んだ線の先。高さは眉頭の下とそろえる

カメラを使うので https で開く必要がある（GitHub Pages など）。

## 使っているもの

- `lib/` … MediaPipe Tasks Vision 1.2.3（Apache License 2.0）
- `model/face_landmarker.task` … MediaPipe Face Landmarker のモデル（Apache License 2.0）
