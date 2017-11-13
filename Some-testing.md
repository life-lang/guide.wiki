***
# An intro guide.
***
### ff

This guide will introduce you using a very top-down approach.

We start by showing you why to use Life.

After,
. we show you how to organize/structure directories.
. We show you how to structure directories.

[Macro view of Project writed in Life]

#### Controlled-environments
Keywords: _environment, signal, observer._

Content of insights,bundles,HelloWorld.insights.bundle.life:

```
Pre-defined data:
    .~HelloWorldMessage := 'Hello, world!'

Speaker (as actor)
    say_HelloWorld (as action)
                    ] (*    []  v" .SomeDisplayDevice, [.show, .~HelloWorldMessage]
                                v* SentMsgToDevice
                            ?* SentMsgToDevice
                      *)
```


```
Pre-defined data:
    .~TargetFilePath         := '/home/me/myfiles/file1.txt'
ro  .~OpenFileForReadingMode := 'r'

FileReader (as actor)
    read_File (as action)
                    i { .~TargetFilePath }
                    o {}
                    ] 
                      v (*  []  v" .raf(RandomAccessFile) := [ .~TargetFilePath, .~OpenFileModes ]
                            ?* FileNotFoundException
                            ?* IOException
                         *)
                      v (*  []  o 
                                    v" .~line := .raf [.read!]
                                    v? .~line is_Null
                                        v break
                                    v" .~line := .~line [.trim!]
                                    v" .~lines [.append .~line]
                            ?* IOException
                        *)
                      v (*  []  ? .raf is_not_Null
                                    v" .raf [.close!]
                            ?* IOException
                         *)
```


[Holding values](ccc)

..[Actors](ccc)
..[Processes](ccc)
...[Phases](ccc)

[Holding values](ccc)

[Statements](ccc)
..[checking](ccc)
..[looping](ccc)
..[invoking](ccc)
..[emiting signals](ccc)

[File name prefixes](ccc)
[File name extensions/suffixes](ccc)


Edit the file: insights,MyFirstLifeProgram.bundle.life

## Action naming style:

The Life style is:

<a verb>_<a preposition>_<A Name>_<another preposition>_<Another Name> (as ...)
        indent of 16
        ] ...

Strange in the begining. We know.

So, valid action names:

* say_HelloWorld
* send_Message_to_User
* wait_for_Message_before_acting

Value-holders (variables, constants) names start with an uppercase letter. Uppercase letters join words.
So, valid action names:
* CustomerName
* TargetCityName
* NameOfTargetCity is a valid name, but disencoraged because 'of' preposition.

Comparison
We saw, during years, f

| Statement | Character |
|-----------|:--------:|
| if          | ?|
| loop        | o|
| emit signal | *|

| Statement | Character |
|-----------|:--------:|
| may fork  | +|
| join      | v|


| Action name | action body        | | |
|-------------|:------------------:|-|-|
| ```say_HelloWorld (as action)``` |         | |
|                                  | ```]``` | |
|                                  |         | ```...statements...``` |



## Intro.

Life computer programming language was shaped to make easy write parallel/concurrent programs.
With parallel/concurrency and object-oriented-thinking in mind, we've got the point that one simple
character could signalize a parallel operation. As well as another simple character could signalize
a serial operation. And that so on.

So, that's it.

One simple character for:
* Checking values (if);
* Looping (while);
* Emiting signals;
* Sending messages;

About object-oriented-thinking, we have:
* Actors;
* Invariants;
* Domain-modeling
* Processes;
* Entities;
* Rules;

### 'Hello, world!!' example!

<myprojecthome>/src/main/life/HelloWorld/insights/bundle/HelloWorld.bundle.life

```
PreDefs<br>
                .~MsgHelloWorld := 'Hello, World!!'

say_HelloWorld (as method)
                ] v" {System}.out} [println, .~MsgHelloWorld]

MainEntryPoint (as method)
                ] v! . [say_HelloWorld!]
```

ValueHolders datatypes:

. Integer (e.g., $MyAge)
. Decimal (e.g., $MyAge)
. Text    (e.g., .~MyName)
. Object reference (e.g., .Customer)

***
The simple form to test a variable content is using the '?' command. It is the 'if' in many others languages.

You can parallel tests! So,

+? $a == $b
        # $a equals $b
+? $a > $b
        # $a greater than $b
+? $a < $b
        # $a lesser than $b
vz
        # Hmmm... ...will not be executed!! Never!!

***
Notes about design choices:
- jkj