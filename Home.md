[![PyPI version](https://badge.fury.io/py/tai5-uan5_gian5-gi2_hok8-bu7.svg)](https://badge.fury.io/py/tai5-uan5_gian5-gi2_hok8-bu7)
[![Build Status](https://travis-ci.org/i3thuan5/tai5-uan5_gian5-gi2_hok8-bu7.svg?branch=master)](https://travis-ci.org/i3thuan5/tai5-uan5_gian5-gi2_hok8-bu7)
[![Coverage Status](https://coveralls.io/repos/github/i3thuan5/tai5-uan5_gian5-gi2_hok8-bu7/badge.svg?branch=master)](https://coveralls.io/github/i3thuan5/tai5-uan5_gian5-gi2_hok8-bu7?branch=master)


本專案提供一般人可以用臺灣母語的資訊技術，像是正規化翻譯、語音合成等Web-based服務，可以參考[網頁展示](http://xn--7zrr5mu7u.xn--v0qr21b.xn--kpry57d)，或是加入我們[hackpad](https://g0v.hackpad.com/f4rSgcFTIzz)的討論。

本專案用用[臺灣言語工具](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_kang1-ku7)的parser、模型訓練等功能。

We have four modules to detail with these processes:
- [臺灣言語工具](https://github.com/i3thuan5/tai5-uan5_gian5-gi2_kang1-ku7) is package for low-level string/object manipulations.
- [臺灣言語服務](https://github.com/i3thuan5/tai5-uan5_gian5-gi2_hok8-bu7/tree/master/臺灣言語服務/management/commands) is django app with database format, service API and command-based function block of `臺灣言語工具`.
- [Huē-ji̍p](https://github.com/Taiwanese-Corpus/hue7jip8) is also django apps importing corpus into `臺灣言語服務` format.
- [Ho̍k-bū](https://github.com/i3thuan5/hok8-bu7) contains Dockerfiles with application purpose, written with above packages.

## 文件目錄
* [快速說明](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_hok8-bu7/wiki/快速說明)
* [安裝](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_hok8-bu7/wiki/%E5%AE%89%E8%A3%9D)
* [Taiwanese Corpus語料](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_hok8-bu7/wiki/Taiwanese-Corpus%E8%AA%9E%E6%96%99)
* [執行](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_hok8-bu7/wiki/%E5%9F%B7%E8%A1%8C)
* [開發](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_hok8-bu7/wiki/%E9%96%8B%E7%99%BC)

## 相關專案
* [臺灣言語資料庫](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_tsu1-liau7-khoo3)
  * 母語資料存放規範
* [臺灣言語工具](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_kang1-ku7)
  * 母語parser、寫法轉換、…功能。
  * 翻譯、語音辨識、語音合成等工具整合。
* [臺灣言語平臺](https://github.com/sih4sing5hong5/tai5-uan5_gian5-gi2_phing5-thai5)。
  * 修改`臺灣言語資料庫`的網頁介面
