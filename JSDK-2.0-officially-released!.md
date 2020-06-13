Using JS for more than 20 years, I really love and hate this language.

Looking back on my wish 13 years ago (To make JS development as powerful as Java), after many years, many twists and turns, today I can say loudly: I finally made it!

**[Milestone Version]**

After more than two years of hard coding, the new JSDK (v2.0) was officially released on GitHub last night!

The new version is developed based on ES6 + TypeScript syntax. And defines its own library loading mechanism, which is consistent with the future ES specification. ——Those old and ugly library loading modes is no longer needed.

Here, thank ES6, TypeScript teams first! Vscode also greatly help my develop works. It's really great!
Without their works, JSDK could not reach the new level. Otherwise It only be an enhanced version after 1.0, which be on the same level with YUI/Sencha or react/vue/Angular etc.

**[Significance of JSDK]**

Now, more and more JS developers have realized the benefits of TypeScript syntax, and begin to use TS + VSCode to develop JS libraries or applications. However, the various of basic JS frameworks they chose brought many hidden problems. For example: may not compatible with ES6 syntax; may not use TS syntax; basic features is too weak; not portable; library loading and component definition are really strange.

Let's make a illusion example with java. Java developers generally use the latest Java language specification and write java code on IDE such as eclipse (no one just only uses the outdated Java language specification or write Java code on notepad). However, if there is no JDK, then all Java language specifications are papers, so Java engineers would be busy on writing or integrating "their own JDK". Such Java world must be very chaotic, inefficient and terrible.

If I am a member of "Such Java World", I have to learn "their own JDK" used by various of companies from beginning for finding a java job. Sad and helpless!

But today, the chaotic JS world can sees two very good things:
* One is ES6 and TS syntax enable JS syntax supports to the level of compile language.
* Second is JSDK 2.0 full plays all the advantages of ES6 and TS syntax, and can completely solve the long-term confusion of JS general base library.

**[New Features]**

Many new features and functions, I won't repeat here, look at the official guides:
https://fengboyue.github.io/jsdk/docs/#/en/quick

**[Future Road Map]**

In version 2.x, only bugs fixes and little functions, no major features will be released.
In version 3.0, it is planned to provide animation library and game library, which will bring direct help to animation and game development.
(The JSGF game framework in version 0.6.x will be rewritten by TS language and ported to 3.0)
