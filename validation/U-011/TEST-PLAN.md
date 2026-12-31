# U-011 · The app in Portuguese test plan

Start with the Windows program, the paired SHIELD on the cable and at least one page of your own with buttons and a widget. Note its name.

# | Step | Expected
---:|---|---
1 | Set Android to Portuguese (Brazil) and open the app. | **Início**, **Controle**, **Projetos** and **Agentes**, and the header in Portuguese. Your pages, buttons and theme are as before.
2 | Open each place, **Mouse e teclado** and **Ajustes**, in portrait and in landscape. | Every text is in Portuguese, whole and without overlap. No word on a key is broken in two, and the media keys keep their names inside their shapes.
3 | Tap **Conectar** before a connection exists, open each dialog of **Ajustes** and cancel it. | The dialogs are in Portuguese. **Settings → Tablet → Pair** stays in English.
4 | Connect. Use a media key, a button that opens an app and one that is blocked. | The bar at the bottom answers in Portuguese and names the permission to allow.
5 | Choose a project and open each tool that you have set up. | Lists, questions and results are in Portuguese.
6 | Add a **Relógio** widget. | The time and the date follow the tablet, in Portuguese.
7 | Set Android to English and open the app. | The app is in English, and your pages are still there.
8 | Export the pages, set Android to Portuguese and import the file. | The same pages.
9 | Turn TalkBack on in Portuguese and move over the dock and the media keys. | The names are spoken in Portuguese.

## Acceptance coverage

Specification row | Automated test | Step
---:|---|---:
1 | `TranslationTest`, `PortugueseTest.aTabletInPortugueseReadsPortuguese` | 1 to 6
2 | `PortugueseTest.anyOtherLanguageReadsEnglish` | 7
3 | `PortugueseTest.savedPagesStayWhenTheLanguageChanges`, `DeckPagesTest.aChangeOfLanguageKeepsAPageWithTheNewNameOfHome` | 1, 7
4 | `LayoutTransferTest.aPageMayHaveTheNameThatHomeHasInThisLanguage` | 8
5 | `TabletPortraitPortugueseTest`, `TabletLandscapePortugueseTest` | 2
