# Getting Started

To create translations for Daggerfall Unity, you’ll need the following to get started:

1. A working setup of [Daggerfall Unity](https://github.com/Interkarma/daggerfall-unity/releases). Setting up using the [DaggerfallGameFiles method](https://forums.dfworkshop.net/viewtopic.php?f=5&t=2360&p=27538#p27538) is recommended, but you can also use [Steam release](https://www.dfworkshop.net/using-steam-release-of-daggerfall-with-daggerfall-unity-updated/) to get started.
2. A CSV editor such as Microsoft Excel or Google Sheets. You also can use any good text editor, but it’s more convenient to use a dedicated spreadsheet or CSV tool. _Whichever tool you use, always ensure your files are saved in UTF-8 format, never ANSI or something else._
3. A suitable TTF or OTF font representing your alphabet. The built-in fonts have a full complement of Latin characters, but you’ll need to provide a font with the appropriate characters for whatever dialect of Kanji, Cyrillic, Hangul, etc. you are writing in.
4. A way of extracting ZIP files and creating new ZIP files to distribute your translations. This functionality is built into Windows and other major operating systems.

Throughout this whole process, we’ll be placing files somewhere in the _DaggerfallUnity_Data\StreamingAssets_ folder. Start by locating the below path in your Daggerfall Unity installation.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/58905548-9705-47b9-bf79-db6745415cd9)

# Selecting Fonts

If you’re writing translations using Latin characters (e.g. English, French, Italian, Spanish), you can skip this section. The built-in Daggerfall Unity fonts contain a full complement of Latin characters. But if you still want to assign a new font for other reasons, then keep reading.

You will need to supply a TTF or OTF font representing all the [Unicode](http://www.unicode.org/charts/) characters required for your alphabet. Daggerfall Unity uses standard Unicode codes for all text. If any characters are missing from your font, these will not display correctly in game.

Rather than use any specific language or dialect, this tutorial will use pseudo localization (e.g. ƥƨèúδô ℓôçáℓïƺáƭïôñ) to demonstrate how to setup your custom font and alphabet file so the correct characters are imported. I’ll be using the versatile [NotoSans-Regular](https://fonts.google.com/noto/specimen/Noto+Sans) font to demo this process.

_Tip: When selecting your own font, try to pick something that also contains a full complement of Latin characters. This is important so any untranslated parts of your work will still display correctly in default English. NotoSans is a great font family for testing as it has versions which contain glyphs for almost every alphabet._

# Replacing Fonts

Once you’ve selected your fonts, you’ll first need to copy them into a place where Daggerfall Unity can find them and rename font files so the runtime knows to use them.

In below screenshot, I’ve copied NotoSans-Regular.ttf into _StreamingAssets/Fonts_ and renamed file to **FONT0003-SDF.ttf**.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/660bed44-bbcc-4dd8-bf97-ddc6355131fa)

This informs DFU to use the selected font to replace FONT0003, which happens to be the font used for most general text in the game. Repeat for any other fonts as needed.

_Tip: All fonts must be TTF or OTF with standard Unicodes. The legacy 8-bit pixel fonts (FNT) are not suitable for writing translations and can be ignored. Font rendering will be forced into SDF mode to display translations correctly._

# Editing CSV Files

To get started on translating Daggerfall Unity, a master set of CSV files in English are included in _StreamingAssets/Text/Master Localization CSV Files_.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/f37bf5bc-1020-4a44-aad9-fa3ec12f6507)

To use one or more or these files, copy the master file into _StreamingAssets/Text_ and edit with your language changes.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/d4893738-c29e-4c0d-b4fd-eb9deff52b0b)

To translate text, simply open CSV file in a spreadsheet program, rewrite the text in a cell, then save and run game to test.

Example below uses Excel to edit a string in **Internal_Strings** and change the _Value_ field in row 3.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/34aa0c02-28ad-4f52-9c8f-1f4165fb5a8d)


_Tip: Never change the contents of Key column. This is how the game knows which text your translation should map to. Only change text in Value column._

Save file and run the game, then you'll see translation in place of the original text.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/4eb0c31c-0ea5-40d3-a7f2-5d6060b95f29)

# RSC Markup

In some CSV files, you’ll note there are markup codes enclosed in [square brackets] and variables starting with a % symbol. Example below from **Internal_RSC**.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/c26bc3fe-63d5-4c38-8629-e2ba54ccad89)

When translating this text, do not translate the markup codes in [square brackets] or variables preceded by a %. Here’s an example pseudo translation of above. Note that markup like **[/center]** and macro variables like **%ark** are not translated.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/864e1ec2-864c-4261-9cec-a4a394d43cd8)

After saving this text and restarting game, translation is active with formatting and variables intact.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/d1add416-5b29-4f6d-960f-6280d220e0e8)

_Tip: Depending on your language, you might need to add additional line breaks or formatting to ensure all text fits in the available space._

That’s the most technical aspect of writing translations out of the way. As a general rule, just follow the usage in the Master CSV files and you should be able to translate everything over time.

Now that you know how to add fonts and translate text, the following pages will individually cover the major game systems where text is found.

_Under construction - see blog page [Translating Daggerfall Unity](https://www.dfworkshop.net/translating-daggerfall-unity/) while this is being written._