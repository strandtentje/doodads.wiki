setting up the runtime 
======================
downloading, installing, prerequisites 
--------------------------------------

You may acquire a runtime suitable for your machine [on the releases page](https://github.com/strandtentje/doodads/releases) - note that at the time of writing this, there's only a current build for linux amd64. Reach out if you'd like a build for something else or need help compiling. It should be "as simple as" using the .net core SDK to build the Release configuration of the solution file. 

For using doodads, it is necessary to have the .net core runtime [which microsoft provides here](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) - it's also likely it's already available in your distributions package manager; .net is an open source thing these days. But yeah, you'll have a runtime running on a runtime. I guess, just DOJAI (don't overthink just accept it)

The doodads runtime may live whichever directory has your fancy; it's generally acceptable on linux to stick it under `/opt` ie. `/opt/doodads` with `tar xf release.tar.gz -C /opt`. Optionally for convenience use `update-alternatives` (or whichever approach your particular distro uses it) to make sure it ends up symlinked in a `/bin` that your `PATH` touches. On my debian machine I would use `update-alternatives --install /usr/bin/doodads doodads /opt/doodads/Ziewaar.RAD.Doodads.RuntimeForDotnetCore 1234` 

starting it
-----------

Starting the runtime is as simple as executing the only file in the archive with an execute flag, which is `Ziewaar.RAD.Doodads.RuntimeForDotnetCore`, in the shell that is `./Ziewaar.RAD.Doodads.RuntimeForDotnetCore` or if you've done the symlink-to-`/usr/bin` thing, `doodads` is enough. In particular for the purposes of this guided tour, it's advisable to run this binary in a shell, so we may inspect what it tells us - so, go ahead, start her up :)

interpreting the output and logs
--------------------------------

The primary (and generally only) method of communicating runtime status is a console printout of the logger. The logger may feel a bit boutique because it is; it's a custom piece designed after I got a bit annoyed by the enterprisiness and unfriendly output of Serilog. I wanted things to work a bit differently and be visually less overwhelming and this is my pet project so I can just do that.

<sub>Not to the detriment of Serilog. Serilog is really great and anyone should keep on using it for anything serious. But if you want this logger in your own project, check out the ttlog repo. It is controversially, entirely incompatible with dependency injection.</sub>

Note in particular, the logger groups log lines by reporting their shared time (and date) prior to outputting the log line itself, and used a fixed-width log level code. This is to maximize horizontal space and aid in legibility and visual grouping. The log levels are as follows;

```lang=csharp
    public enum LogLevel : byte
    {
        // Low level stuff uninteresting to anyone except when things go very wrong - 
        // roughly equivalent to Serilog's Debug
        Tech = ConsoleColor.Blue,
        // Still uninteresting; nothing positive, nothing negative, just observations.
        Info = ConsoleColor.Magenta,
        // Good news level! Has no common equivalent, but will mark messages you're likely
        // waiting for to do the next thing
        Cool = ConsoleColor.Green,
        // You and/or the user is doing something that's not quite right; not a disaster by definition.
        Warn = ConsoleColor.Yellow,
        // Doodads runtime itself has gone and done a mishap of its own creation and recovered; 
        // not your fault, not a big disaster by definition
        Oops = ConsoleColor.DarkYellow,
        // We stopped doing something and it was for a bad reason, but the app didn't die; 
        // look for Warns or Oopses
        Fail = ConsoleColor.Red,
        // The app stopped. This may be because we just told it to, but it may also be because
        // something so bad happened the runtime decided to pack up and go home.
        Stop = ConsoleColor.DarkRed,
    }
```

Now we know how to read the log levels, let's see what it's saying;
```
  Info ├ Logger into [file=/home/user/.config/ziewaar-doodads/log/261001 201829-rob-PID1234.log.html] has started
  Tech ├ Before starting logger, zipped old [log=261001 192646-user-PID1234.log.html] into [zip=2610.log.zip]
```

This tells you where the log files may be revised later, and how previous log files were compressed to de-clutter the log directory. The log directory generally ends up being a sub directory of the `ziewaar-doodads`-directory in whatever the `%APPDATA%`-equivalent is on your platform. Note that log files are persisted as HTML, rather than plain text. This is to:
1. Aid in legibility; who realistically doesn't have a browser in `{% &current year %}`
2. Aid in write speed; the file is kept open (obviously), and instead of a fully formatted log line, the parameters and a reference to the log template are written as a JSON line.

Let's perhaps observe our first `Oops`, depending on the release you're working with;
```
 Oops ├ Missing Category, Title or Description attributes on [typeName=FindInFiles]
```

This is an exemplary `Oops`; the runtime will tell the world during runtime that I, the developer, have not documented a thing. That's my bad. I'll get around to it.

We'll go over one boring log entry before moving on to actually seeing doodads work;
```
  Info ├ Reloading [program=site.rkop]
  Tech ├ Found [definitions=(unnamed), Categorized Services, Service Documentation, Service Head, Service Settings, 
       │ Service Events, Skeleton, H1, H2, Paragraph, Link, Detail, Item Detail, Property List, Property] in [file=
       │ site.rkop]
```

This means that a configuration file named `site.rkop` was read, and that there was some stuff in it. This file comes with the default program that is included in a doodads release. Note that even though we call things that run in doodads "a program" or "programmes", there's not a lot of programming involved, rather, it's all configuring. Consider it a program in the TV-programme sense of the word, or, perhaps more suitably, the way a marble run is "programmed".

This default program that comes with doodads isn't a very good example of a nice doodads program, but it does something interesting and useful; it allows you to read the documentation for all the distinct components that doodads has. So, here's that last log line and it's `Cool`:

```
  Cool ├ Webserver started on [prefixes=http://+:8243/]
```

That means the webserver serving the documentation has been launched on port 8243, and any hostname/ip the machine had at the time of startup. Note that when running on windows, you may get a UAC prompt. On Windows, doodads needs permission to start a webserver, and tries to acquire that permission by running some `netsh` commands as administrator. 

So, go to `http://localhost:8243/` in your browser and have, a little browse. I'm sure it will all not make sense, but this is a doodads programme. We'll get around to making your own in [step 2](step2hellorld)