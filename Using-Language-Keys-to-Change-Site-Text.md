Dolphin features a powerful language system that makes it possible to translate almost every part of the site. This is done with what are called Language Keys.

**What's a Language Key?**

A Language Key is a kind of placeholder text, which allows a button, page, title, etc. to be shown in different languages based on the user's language settings. Most language keys look like this:

`_exampleLanguageKey`

When Dolphin sees this text, it checks the database for matching keys. When it finds one, it looks up the value for that user's language. So for example, User A will see the text on the site as "Example Language Key", while User B will see "Ключевые Примеру Язык". Almost all non-user-added text in Dolphin uses Language Keys.

**Managing Language Keys**

Language Keys are managed with the rest of the language system, from the Admin Panel => Settings => Languages. It looks like this:

![](http://i.imgur.com/LmMgrrN.png)

For this tutorial, we'll focus on the first page ("Keys"). It only has a search box, which allows us to search for existing Language Keys. To search, enter the Language Key or display text you want to edit, and then check the Filter box. You should see some results if there were matches. Let's search for the "_copyright" Language Key to edit the footer's copyright text:

![](http://i.imgur.com/nr0J367.png)

You can also search for the display text if you don't know the actual Language Key:

![](http://i.imgur.com/7bwfLZX.png)

To preview or edit the results, click the Edit link next to the Language Key. This will open an edit window with the display text for each installed language:

![](http://i.imgur.com/VSLhP8c.png)

To edit, change the String Text value for your language and click the Save button. Changes should take effect almost immediately. If not, try clearing Dolphin's cache from the Admin Panel => Tools => Cache, and click the Clear All link.