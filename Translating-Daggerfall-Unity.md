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

# Building Names

_Note: It is now possible to override the building name generation using a **FormulaHelper.GenerateBuildingName()** override. This override will need to be written in C# and distributed in a .dfmod along with your other translations, but allows for custom generation rules suiting any language._

Building names are composed using Part A and Part B components found in Internal_Strings starting from row 901. See [this article](https://www.dfworkshop.net/building-names/) for a more detailed explanation of how Daggerfall creates building names from a seed.

This text is exposed as-is. You’ll need to translate building name parts so these makes sense to your language’s grammar rules. Example below in pseudo localization.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/a8df1a87-3bf4-41f3-8b72-aa715d07fd55)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/becdd0c8-5c08-4314-8458-70380fbf3704)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/af90246d-6652-4cc9-9075-a5334f617eb9)

# Locations

Unlike building names, location names are not procedurally generated from seed. These are simply string literals in MAPS.BSA inside Daggerfall’s game data. This data is a combination of bespoke names and many randomly generated names created at development.

This text is exposed as-is in Internal_Locations. You can use whatever process works best for your language to translate location names. Connecting your spreadsheet to a translation API might help you bulk translate the names, followed by hand-tuning as necessary.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/621b4459-f610-4358-8bc5-346abb4c0e5a)
![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/ffb90886-23d1-4bf7-a1e1-b1151fb3493b)

# Quests

Quests use a text-based file format with QRC (text) and QBN (logic) parts. To translate quests, copy files from _StreamingAssets/Quests_ into _StreamingAssets/Text/Quests_ folder and append **-LOC** to filename.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/6cf18918-5c37-4b62-bb30-2851053f9d24)

Then open text file and translate strings in QRC section. Be careful not to change any markup or data strings. Examples of these kinds of string in quests are **<-->** (separator for alternate/random text blocks), **<ce>** (center format token), **Message: 1031** (starts message data), **%pcn** (a macro).

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/d3a078b9-30d0-4ac4-b12f-d80b5cd486d4)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/2656d23f-0e48-42ee-9b0e-3df1caa61089)

_Tip: You can delete the whole QBN: section from translated quest files to save space. This is never read from translated quest files. The logic part of quests is always read from the source quests location in StreamingAssets/Quests._

# Books

In Daggerfall Unity versions prior to 0.15, books were converted at runtime from classic BOK*.txt format. This has drawbacks such as books containing formatting errors and not supporting Unicode characters.

From version 0.15 and later, books are included in the _StreamingAssets/Text/Books_ folder using a new text format compatible with localization system. This enables Unicode characters for books and opens fixes to book spelling, grammar, and formatting via open source pull requests.

To edit a book, locate the book file in _StreamingAssets/Text/Books_ and translate the contents. As covered earlier, don’t translate any markup content such as **[/font]** or **[/center]**.

Below is a the beginning of The Faerie (BOK00006-LOC.txt). The file names are the same as classic, except with -LOC appended. Internally these files are in a new format.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/5258aff4-1a48-483e-9146-daeea5d14902)

The tags at start of book file contain data about that book. Some of this data is visible in-game e.g. **Title:**. Some tags control how book is released e.g. **WhenVarSet:** prevents book from being available until after a global variable is raised. Don’t translate the tags themselves or any non-text values (e.g. numbers, True/False). Translating text values like the title is OK.

To translate, edit the book contents as we did earlier then save file and restart game. Following is an example pseudo translation of above.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/1d4f609f-d223-4539-8bdd-793ab67d038b)

The translated book now displays in game as below. Title, author, tooltips, and content are all translated.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/a1bf381b-3417-4610-b9a8-a26610355a30)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/3aa38237-b9f9-4c5b-b763-e139a2ef9315)

_Note: The default title font is missing some characters that display as a ? instead. This is because the title font does not contain a matching Unicode character for these glyphs. Replacing the title font with one containing these Unicodes will correct problem._

## Book Images

Books files can also reference images placed in _StreamingAssets/Text/Books/BookImages_ folder. In this example, an image is saved into this folder as **test1.jpg**.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/c4f601aa-b22d-4225-a68f-2069bed1afc6)

It is then added to book directly below title using the **[/image={filename}]** markup like so.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/7f7870bf-1842-40cc-a04b-ee353d251e9f)

The added image displays in-game when player opens book.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/19a0d838-7c37-49e9-9665-e4e27d068324)

_Note: Book images are always scaled and centred on their own line. At time of writing, there’s a bug where book image is not properly clipped to scroll area._

## Book Scaling and Colours

It’s also possible to adjust book scaling and colours using the [/color={RGBHex}] and [/scale={value}] markup like so.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/4bfcf482-2f35-41f1-b22f-636b8d6ab47d)

This changes the colour and scale of the first paragraph. Like other formatting, colour and scale reset at every newline. The untranslated portion of book follows the first paragraph.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/5abfc618-ca79-4565-9fef-6223fb6e0e90)

## Biography Text

Biography text can be edited directly in _StreamingAssets/BIOGs_. In below example, one of the questions and answers in **BIOG00T0.txt** (e.g. Mage class) have been translated.

_Note: It is very important not to translate the non-text parts or formatting of this file. Incorrect changes can crash the game or cause other problems._

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/e48e7673-31a3-4b5c-9f9e-e44ac32a08f3)

This will display in-game like below.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/38190813-7d3f-43fc-a70f-03e0c64d25c8)

# Faction Text

Edit the canonical name of factions and NPCs using the **Internal_Factions.csv** file in _StreamingAssets/Text_.

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/dde9b4c8-b088-4458-abf0-2f89b986fad2)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/0556bd83-91f8-4d6a-a446-c16229d7a0dd)

# Menus

Menu text can be edited directly in _StreamingAssets/Text_. These are special CSV data files, but still in the format _key, value_. As fonts are loaded earlier than mods, it’s now possible to translate menu text. An example below.

_Note: The key is not changed, only the text value._

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/cd76bf2b-4c14-4bce-9a3f-aa68b2af1334)

![image](https://github.com/Interkarma/daggerfall-unity/assets/10426244/12c94365-d382-4a64-a4d2-c8ed6daac986)

# Images, Sounds, and More

It’s also possible to translate menu image, sounds, and more using loose files in StreamingAssets. This is beyond the scope of this article. See [Daggerfall Unity Modding System](https://www.dfworkshop.net/projects/daggerfall-unity/modding/) as a starting point.

# Distributing Translations

As translations are just a collection of loose files spread throughout StreamingAssets, they can be distributed as a zip file. After testing, bundle all your changed text files into a single .zip archive with correct paths and release.

The end user then needs only unzip whole archive into StreamingAssets while keeping paths so everything goes into the correct folder.

Please consider the source text files can change over time. It will become necessary to maintain your translation mod to ensure it remains compatible with new versions of Daggerfall Unity.

# Get Help

A few teams have been through the process of translating Daggerfall Unity now, and you can learn from their work. Daneel53 from the French translation has kindly posted an augmented tutorial that covers their process in great detail.

https://forums.dfworkshop.net/viewtopic.php?p=66738#p66738

The Translation area of the forums is also a great place to ask for help from the international community.

# Conclusion

As of Daggerfall Unity 0.15, its now possible to translate the game using simple font and text files distributed as a .zip archive. It’s no longer necessary to use Unity Editor or package a .dfmod. Simply edit the required text files and distribute in a .zip archive.

Almost the entire game can be translated at time of writing, with some limitations. Notably, it’s not yet possible to translate random name banks and faction names require a new game to take effect. Also, editing some files incorrectly can break the game if file edited incorrectly. These limitations will hopefully be improved in future releases.

I hope this article proves useful to Daggerfall Unity players around the world. Best of luck to everyone working on translations!