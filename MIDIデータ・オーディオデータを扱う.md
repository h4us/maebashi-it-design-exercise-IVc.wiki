# MIDIデータ・オーディオデータを扱う


## MIDI

### ハードウェア

TBA

### ユーティリティ・ソフトウェア

複数のソフトウェア間やネットワーク経由でMIDIデータをやり取りするためのユーティリティやソフトウェア

#### macOS

- https://help.ableton.com/hc/ja/articles/209774225-%E4%BB%AE%E6%83%B3MIDI%E3%83%90%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B
- https://help.ableton.com/hc/ja/articles/209071169

上記リンクで触れられている通り、OS組み込みのユーティリティが存在する。

#### Windows

- [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)

#### Linux, クロスプラットフォーム

- [Jack Audio Connection Kit](https://jackaudio.org/)

### 規格について

#### 現行規格としてのMIDI1.0の概要
- https://amei.or.jp/midistandardcommittee/MIDI1.0.pdf
  - 電気的な規格としてのMIDI
    - [5ピンDIN](https://www.google.com/search?sca_esv=578070544&rlz=1C1FQRR_jaJP983JP983&sxsrf=AM9HkKlYbM7z5eeMk_H3dgNIZ3h97KdCuA:1698743698267&q=5pin+din&tbm=isch&source=univ&fir=EcRAZG5AVhRo9M%252CM8xdg8_nzEls4M%252C_%253BNMINvDksx8LGkM%252CAIZ2XYM_vl1KuM%252C_%253BxNEn7cQs9DzSLM%252CcdG1H94wj7mURM%252C_%253BPyRdxOBDVBjXuM%252CzotQlervjZn4aM%252C_%253BlqYgxwkbgLk-wM%252CtSlloeQ0s3OGzM%252C_%253BxEuFVFX3_87qJM%252CBlnPuKXC11K6cM%252C_%253BT6LEkOyCuUbf9M%252Cp6N5urrXqOPNLM%252C_%253BwajIH4pLpcEnPM%252CAmWHNRAJTtfajM%252C_%253BtXjQhXxWu-2jRM%252CMPGdv4PTOogVFM%252C_%253BtpEo1dKgQo0PaM%252CIT53cyMqIftVnM%252C_&usg=AI4_-kRrbNctVG28_aSW_Ylo9LT2-CzESA&sa=X&ved=2ahUKEwiph8y1-Z-CAxXae_UHHeKYA2MQjJkEegQINxAC&biw=2070&bih=1435&dpr=1.5)
    - 全２重通信（= 一方向への通信に一本のケーブルが必要）
      - 送信と受信が別のケーブルになる
      - コンピューターと接続する場合、現在はほぼUSB経由の接続なのでそんなに意識することはない..
  - プロトコルとしてのMIDI
    - メッセージの種類
      - チャンネル
        - 一方向の接続あたり最大16チャンネル
      - ノートオン・オフ、ノートナンバー、ベロシティ
      - コントロールチェンジ
      - システム・エクスクルーシブ・メッセージ

#### 代替規格・OpenSoundControl / 次世代規格・MIDI2.0

- https://amei.or.jp/midistandardcommittee/MIDI2.0/MIDIspcj2.html


### マッピング

- 規格の項目で触れたとおり、基本的に使えるデータサイズが7bitに制限されるため、0-127までの数値しか扱えない
- 映像表現などにおいてより解像度の高い範囲の数値を扱わなければいけない場合に工夫が必要。
  - 例として、色情報としてのRGB = [ R:0-255, G:0-255, B:0-255 ] ..すでに足りない..！

#### 補完のバリエーション

#### ソフトウェア

#### コントローラ側で補完する、規格における特殊な機能を利用して値の範囲を拡張する

- LSB / MSB
  - Lowest significant bit(byte) / Most significant bit(byte)
    - ２種類以上のノートナンバー / コントロールナンバーを組み合わせてひとつの値として扱う（= 14bitの解像度） 
- 差分動作（ジョグホイールなど）
  - 停止位置から動いた分の数値をメッセージとして送り、ソフトウェア（またはハードウェア）に残りの計算は任せる
    - マウスホイールと仕組みは近い


## オーディオ

### ハードウェア

TBA

### ユーティリティ・ソフトウェア

複数のソフトウェア間やネットワーク経由でMIDIデータをやり取りするためのユーティリティやソフトウェア

- https://help.ableton.com/hc/ja/articles/360010526359-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E9%96%93%E3%81%A7%E9%9F%B3%E5%A3%B0%E3%81%AE%E5%85%A5%E5%87%BA%E5%8A%9B%E3%82%92%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95


上記リンク参照

#### macOS

- [BlackHole](https://github.com/ExistentialAudio/BlackHole)
- [Soundflower](https://github.com/ExistentialAudio/BlackHole)
  - M1 以上だとサポートしていない..

#### Windows

- VoiceMeteer

#### Linux, クロスプラットフォーム

- [Jack Audio Connection Kit](https://jackaudio.org/)
