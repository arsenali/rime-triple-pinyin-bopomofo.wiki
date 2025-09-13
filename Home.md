Welcome to the rime-triple-pinyin-bopomofo wiki!

# 安裝說明

同李氏三拼，請參考：

[安卓版和windows版](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki/安卓版和windows版)

[苹果版](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki/苹果版)

---
本頁面主要對去重原理進行介紹。

# 第二碼去重原理

第2碼聲母去重是本方案去重的關鍵，在第二碼中，通過“聲介韻”組合消除第一碼中的共鍵聲母，规则包括：

 1. ㄍ/ㄐ, ㄎ/ㄑ, ㄏ/ㄒ：
 因為ㄍㄎㄏ只跟空介及介母ㄨ，ㄐㄑㄒ只跟介母ㄧ、ㄩ，所以共鍵聲母被自然區分，
 例如只有ㄍㄚ而沒有ㄐㄚ，所以ㄍ/ㄐ+ㄚ=ㄍㄚ，只有ㄐㄧ而沒有ㄍㄧ，所以ㄍ/ㄐ+ㄧ=ㄐㄧ；

 2. 零聲母音節：
 根據介母的不同分別分佈在4個區域；

 3. ㄓ/ㄗ, ㄔ/ㄘ, ㄕ/ㄙ, ㄖ/ㄈ：
 由於這8個聲母都不跟介母ㄧ、ㄩ，所以把ㄓㄔㄕㄖ類音節放在第1、3區，把ㄗㄘㄙㄈ類音節放在第2、4區。
 注：7個空韻音節“ㄓㄔㄕㄖㄗㄘㄙ”也需輸入一個韻母“ㄭ”（和韻母ㄛ共鍵）。

通過以上規則，任意前兩碼“聲介韻”組合將會產生三個不同的音節，將在第三碼中進行去重。

<br>

---
# 五類漢字編碼

和李氏三拼方案一樣，本方案亦可輸入原碼、全拼、拼音、注音、國羅等五類漢字編碼，請參考：

[五類漢字編碼](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki#五类汉字编码)

<br>

---
# 主題（皮膚）

本方案和李氏三拼共用主題和皮膚，請參考：

[主題（皮膚）](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki#主题皮肤)


<br>

---
# 鍵盤操作

同李氏三拼，請參考：

[鍵盤操作](https://github.com/arsenali/rime-triple-pinyin-lssp/wiki#键盘操作)

