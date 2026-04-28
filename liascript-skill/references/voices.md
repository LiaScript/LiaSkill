# LiaScript Text-to-Speech Voices

This is a complete reference of available TTS voices for LiaScript narrator comments and effects.

## Usage

Set default voice in header:
```markdown
<!--
narrator: US English Female
-->
```

Override in specific comments:
```markdown
--{{1 German Male}}--
Dieser Text wird auf Deutsch gesprochen.
```

## Available Voices

### English

| Voice Name | Description |
|------------|-------------|
| US English Female | American English, female |
| US English Male | American English, male |
| UK English Female | British English, female |
| UK English Male | British English, male |
| Australian Female | Australian English, female |
| Australian Male | Australian English, male |

### European Languages

| Voice Name | Language |
|------------|----------|
| German Female / Deutsch Female | German |
| German Male / Deutsch Male | German |
| French Female | French |
| French Male | French |
| French Canadian Female | Canadian French |
| French Canadian Male | Canadian French |
| Spanish Female | Spanish (Spain) |
| Spanish Male | Spanish (Spain) |
| Spanish Latin American Female | Latin American Spanish |
| Spanish Latin American Male | Latin American Spanish |
| Italian Female | Italian |
| Italian Male | Italian |
| Portuguese Female | Portuguese (Portugal) |
| Portuguese Male | Portuguese (Portugal) |
| Brazilian Portuguese Female | Brazilian Portuguese |
| Brazilian Portuguese Male | Brazilian Portuguese |
| Dutch Female | Dutch |
| Dutch Male | Dutch |
| Polish Female | Polish |
| Polish Male | Polish |
| Russian Female | Russian |
| Russian Male | Russian |
| Czech Female | Czech |
| Czech Male | Czech |
| Danish Female | Danish |
| Danish Male | Danish |
| Finnish Female | Finnish |
| Finnish Male | Finnish |
| Greek Female | Greek |
| Greek Male | Greek |
| Hungarian Female | Hungarian |
| Hungarian Male | Hungarian |
| Norwegian Female | Norwegian |
| Norwegian Male | Norwegian |
| Romanian Female | Romanian |
| Romanian Male | Romanian |
| Slovak Female | Slovak |
| Slovak Male | Slovak |
| Swedish Female | Swedish |
| Swedish Male | Swedish |
| Ukrainian Female | Ukrainian |

### Asian Languages

| Voice Name | Language |
|------------|----------|
| Chinese Female | Mandarin Chinese |
| Chinese Male | Mandarin Chinese |
| Chinese (Hong Kong) Female | Cantonese |
| Chinese (Hong Kong) Male | Cantonese |
| Chinese Taiwan Female | Taiwanese Mandarin |
| Chinese Taiwan Male | Taiwanese Mandarin |
| Japanese Female | Japanese |
| Japanese Male | Japanese |
| Korean Female | Korean |
| Korean Male | Korean |
| Hindi Female | Hindi |
| Hindi Male | Hindi |
| Thai Female | Thai |
| Thai Male | Thai |
| Vietnamese Female | Vietnamese |
| Vietnamese Male | Vietnamese |
| Indonesian Female | Indonesian |
| Indonesian Male | Indonesian |
| Filipino Female | Filipino/Tagalog |
| Tamil Female | Tamil |
| Tamil Male | Tamil |
| Bangla Bangladesh Female | Bengali (Bangladesh) |
| Bangla Bangladesh Male | Bengali (Bangladesh) |
| Bangla India Female | Bengali (India) |
| Bangla India Male | Bengali (India) |

### Middle Eastern & African Languages

| Voice Name | Language |
|------------|----------|
| Arabic Female | Arabic |
| Arabic Male | Arabic |
| Turkish Female | Turkish |
| Turkish Male | Turkish |
| Swahili Male | Swahili |
| Afrikaans Male | Afrikaans |

### Other Languages

| Voice Name | Language |
|------------|----------|
| Latin Female | Latin (classical) |
| Latin Male | Latin (classical) |
| Esperanto Male | Esperanto |
| Welsh Male | Welsh |
| Nepali | Nepali |
| Sinhala | Sinhala |
| Moldavian Female | Moldavian |
| Moldavian Male | Moldavian |
| Albanian Male | Albanian |
| Armenian Male | Armenian |
| Bosnian Male | Bosnian |
| Croatian Male | Croatian |
| Estonian Male | Estonian |
| Icelandic Male | Icelandic |
| Latvian Male | Latvian |
| Macedonian Male | Macedonian |
| Montenegrin Male | Montenegrin |
| Serbian Male | Serbian |
| Serbo-Croatian Male | Serbo-Croatian |
| Catalan Male | Catalan |

## Notes

- Voice availability may depend on the user's browser and system
- LiaScript uses ResponsiveVoice for TTS when available
- If a voice isn't available, it falls back to browser defaults
- Some voices are only available in one gender
- Voice names are case-sensitive

## Language Codes

When setting the `language` metadata, use ISO 639-1 codes:

| Code | Language |
|------|----------|
| en | English |
| de | German |
| fr | French |
| es | Spanish |
| it | Italian |
| pt | Portuguese |
| nl | Dutch |
| pl | Polish |
| ru | Russian |
| zh | Chinese |
| ja | Japanese |
| ko | Korean |
| ar | Arabic |
| hi | Hindi |
| tr | Turkish |
| uk | Ukrainian |

The language setting affects UI translation and default voice selection.
