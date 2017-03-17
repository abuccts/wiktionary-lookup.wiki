Examples for Greek Words
------------------------

Create an instance of `Wiktionary` class first and __set `lang` parameter to `"Greek"`__ ,
```py
>>> from pprint import pprint
>>> from pywiktionary import Wiktionary
>>> wikidict = Wiktionary(lang="Greek", CMUBET=False)
```

* [ελληνικά](https://en.wiktionary.org/wiki/ελληνικά#Greek)
```py
>>> word = wikidict.lookup("ελληνικά")
>>> pprint(word)
{'Greek': {'Part of Speech': ['Noun', 'Adjective'],
           'Pronunciation': [{'IPA': (['[eliniˈka]'], 'el')}]}}
```

* [εσπεράντο](https://en.wiktionary.org/wiki/εσπεράντο#Greek)
```py
>>> word = wikidict.lookup("εσπεράντο")
>>> pprint(word)
{'Greek': {'Part of Speech': ['Noun'],
           'Pronunciation': [{'IPA': (['/ɛs.pɛ.ˈɾan.dɔ/'], 'el')}]}}
```

* [γέρος](https://en.wiktionary.org/wiki/γέρος#Greek)
```py
>>> word = wikidict.lookup("γέρος")
>>> pprint(word)
{'Greek': {'Part of Speech': ['Noun'],
           'Pronunciation': [{'IPA': (['/ˈʝeɾos/'], 'el')}]}}
```
To get a short list of phonemes only, set `phoneme_only` parameter to `True`,
```py
>>> word_phoneme = wikidict.lookup("γέρος", phoneme_only=True)
>>> pprint(word_phoneme)
{'IPA': ['/ˈʝeɾos/']}
```
