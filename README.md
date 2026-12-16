# TOEIC 学習の手帳：アプリの自動更新用

この場所は、「TOEIC 学習の手帳」の Windows 版・Android 版のアプリが、新しい版のページを取りに来るためのものです。
アプリは起動したときに `manifest.json` を見て、版が新しければ変わったファイルだけを取ります。

- `index.html`：手帳のページ（問題・理由・計算の式）。問題は AI が作ったもの、VOA の文、規則の式から機械で作ったものです。
  TOEIC・英検などの試験の問題文・放送文・音声は含みません。
- `voa/*.mp3`：Voice of America（VOA）の音声。VOA の作品は米国政府の著作物で、パブリックドメインです。
- `accent/*.mp3`：Speech Accent Archive（George Mason University）の録音の一部。CC BY-NC-SA 4.0。
  出典：Weinberger, Steven. Speech Accent Archive. George Mason University. https://accent.gmu.edu/
  非営利の学習のためのもので、この部分は同じ条件（CC BY-NC-SA 4.0）で使えます。
- ページの中で使っているもの：
  - WordNet 3.0（Princeton University、WordNet License）
  - Japanese WordNet（Copyright 2009 by the National Institute of Information and Communications Technology (NICT). All rights reserved.）
  - FSRS の既定値（MIT License, Copyright (c) 2022 Open Spaced Repetition）
  それぞれの表示と条件はページの下に出しています。

学習の記録はこの場所には置きません（記録は各端末の中だけにあります）。
