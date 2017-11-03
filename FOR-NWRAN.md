Welcome to the python-pinyin wiki!
# -*- coding=utf-8 -*-
# Author: XL on 20171031
# input Chinese string         teststr = "中文北京市中关村"
# output pinyin list [u'zhong1', u'wen2', u'bei3', u'jing1', u'shi4', u'zhong1', u'guan1', u'cun1']

#Method: python stringtopinyin.py 'ChineseString'

from pypinyin import lazy_pinyin
import pypinyin

import sys


class TextToSpeech:


    def __init__(self):
        pass

    def speak_XL(self, text):
        # syllables = lazy_pinyin(text, style=pypinyin.TONE)
        syllables = lazy_pinyin(text, style=pypinyin.TONE3)
        print("Printing syl by XL: ")
        print(syllables)
        delay = 0

        def preprocess(syllables):
            temp = []
            for syllable in syllables:
                print(syllable)

        return syllables


if __name__ == '__main__':
    tts = TextToSpeech()

    if len(sys.argv[1:]) == 0:
        teststr = "中文北京市中关村汉语拼音与俄语字母对照风格天安门"
        teststr = teststr.decode('utf-8')
        tts.speak_XL(unicode(teststr))
        from pypinyin import pinyin, Style

        sINITIALS = pinyin(unicode(teststr), style=Style.INITIALS)
        sFINALS = pinyin(unicode(teststr), style=Style.FINALS)
        print(sINITIALS)
        print('\n', sFINALS)

    if len(sys.argv[1:]) == 1:
        teststr = sys.argv[1]
        teststr = teststr.decode('utf-8')
        tts.speak_XL(unicode(teststr))
        #tts.speak_XL(sys.argv[1])

