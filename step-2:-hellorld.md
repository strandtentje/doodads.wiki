hellorld
========
setting up a project
--------------------
The simplest possible doodads program runs from the appdata directory, discussed in the previous step; the first file checked in this directory is `boot.rkop` and from there on out others may be invoked and read too. It's however awfully inconvenient to be prototyping in your appdata directory. It's also awfully inconvenient to swap out your entire appdata directory for another one in order to work on another project. So let's not do that. I did it for a while. I didn't love it. I'm not going to explain how to do it. I thought of a better way.

Assuming you're on some window manager and/or vaguely graphical operating system, and doodads is still running from the previous step, type `config` in the console and press `Enter`; this will tell your shell to use your favorite file manager to open the `ziewaar-doodads` appdata directory. Saves on navigation. While in there, make a file called `projects.directory` and key in a full absolute path to a directory you'll be keeping doodads projects. Avoid putting your main big projects directory here, because the runtime is going to be looking here for doodads projects and that might take a minute if your directory is big. Let's assume we pick `/home/user/doodads-projects` - but you may also put multiple directories here, each pointing to individual projects. Whatever feels nice for you. Just don't forget to save it.

Now we need to setup a project directory. To have a proper doodads project directory, at least two files are needed;

1. `project.rkop` - this one may be empty, or a spot to make some notes. Only its existence matters to doodads; it means the directory this file is in, is a project root directory and the runtime should be looking for 
2. `boot.rkop` - this is the first configuration file of your project from which we may start fanning out.

Almost everything reloads automatically or is always taken fresh from disk. There's two maybe three occasions on which you'd want to restart doodads;
1. A new project was added
2. The `boot.rkop` of any project was changed
3. Something exploded terribly (doesn't happen a lot) 

Let's say we made a project under `/home/user/doodads-projects/hellorld`, and made `boot.rkop` and `project.rkop` in that project. We know `project.rkop` can contain whatever, but `boot.rkop` is an actual configuration file. How do we amend this such that we can bend the doodads runtime to our will? 

First, open this project directory in your favourite text editor and convince it `.rkop` files must be opened with `C Syntax Highlighting` - the `.rkop` configuration format is almost entirely compatible with that in Sublime Text and VSCode (Or preferably codium), and I didn't feel like making my own syntax highlighting.

In this `boot.rkop`; put the following lines:
```lang=C
shorthand is accepted;
<<>> : msg("hellorld")
```

If the doodads runtime is still running, `ctrl`-`c` out of it, and start it again. Somewhere in the log then, you'll see:
```
  Info ├ hellorld
```

Meanwhile, in your project directory, depending on your version, you'll have noticed some nonsense was added. Please DOJAI, we'll get around to it. Let's first unpack what we did in `boot.rkop`; 

```lang=C
shorthand is accepted;
```

Doodads is a system of fixed-function services that can be linked together to make them do something together. These services can have pretty contrived names, so the most common ones have shorthands. These are normally not accepted, and it needs to be explicitly specified that we're okay with using those shorthands. In our case;

```
<<>> : msg("hellorld")
```

`msg` means `InformationMessage` (replace it, see what happens) - and `InformationMessage` is a service that formats some text into the log file. 

Any service then, as you can see, is invoked with its name, and in some cases its shorthand. More often than not, services need some extra information to specify how exactly their fixed function behaves. This information goes between the round brackets right after the name of the service; I like to call these the coconuts, and I will call them that in the future. Whatever sits in the coconut, stays that way during the entire runtime of the program. In more technical terms, these parameters are the "Constants" for a service. In this case we pass a constant string. Unlike common programming languages and configuration languages, strings between double quotes have a double function; documenting and being a string. So, where-ever you're using a string to configure something, be sure to use a descriptive string. This may seem strange now, but as we meet more services, the power of this unification of strings and comments, will become evident. 

We shouldn't however gloss over the hieroglyphics that precede our incarnation of `msg`; let's unpack some more. 

The double diamond `<<>>` is a special kind of shorthand that's always allowed (there's a couple of those, but we'll meet them as we go) - it means `Definition()` (try replacing it, see what happens). The `Definition` service is relatively inert; it denotes a subsection of a configuration file which may be referred to by another configuration file. There may be many `Definition` or `<<>>`, provided they all have a different string in their coconut. In the case of `Definition("Alice")`, the diamond equivalent would be `<<"Alice">>`. In our hellorld case however, there's no descriptive string there. That means this is the primary role or entry point of the configuration file.

So now we know, how a configuration file is entered, and how we can configure it to do something. But we're missing perhaps the most crucial part; how do we explain doodads what the relationship is between those two service incarnations? There's one more token we have not discussed yet, responsible for this relationship; the colon operator. Let's unpack how this colon operator makes a relationship, before moving on to step two; 

Any service has a single entry point, when that is reached, it'll start working as configured. You can imagine this entry point lives just before the name of the service. But when it's done working, it needs to pass on whatever it came up with. For that, any service must have exit points, or branches. Every service has at least these three: 
* OnThen : The service has done the most sensible thing, or needs the most sensible thing
* OnElse : The service has concluded with an alternative outcome, or needs something rather transient or changing
* OnException : The service has shit the bed

You can hook up thing to these branches explicitly using some curly brackets and an arrow ligature, and if we'd expand our hellorld example in full, it'd look like this: 
```
Definition() {
    OnThen->InformationMessage("hellorld");
};
```

To the keen-eyed among you, you may already have concluded what's happening here; the colon `:` operator is another shorthand to save us some brackets, names and arrows for the very common situation of "One service has done something, and as a direct result, another service needs to work". The entire contraption of `{ OnThen->SomeStuff(); }` after a service name, can be abbreviated with a single colon to get `: InformationMessage("hellorld")`, or in our fully shorthanded case, `: msg("hellorld")`.

So, fundamentally, .rkop is yaml or json with arrows, and oodles of syntactic sugar to make sure you 
a. Don't have to write so much
b. Don't have to read so much

As we delve deeper into examples, we'll start to appreciate how that becomes very useful in configuring complex mechanisms concisely.