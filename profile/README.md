<p align="center"><img src="https://raw.githubusercontent.com/javafanboys/.github/main/profile/icon.png" alt="javafanboys" width="110"></p>

# javafanboys

**This page is for Java developers who keep hearing that they must learn Rust, TypeScript or Python to build serious software. You do not have to. You can write web pages, browser code, servers, native code, AI programs, desktop apps and phone apps in Java, and they are fast.**

The page has three main parts:

1. [What you can build in Java today](#what-you-can-build-in-java-today): a list of jobs, and the tool for each one.
2. [Popular claims about other languages](#popular-claims-about-other-languages): what is true in them, what people often get wrong, and what they mean for a Java developer.
3. [How to do it, with code](#how-to-do-it-with-code): a short example for every job in the list.

We are Java developers ourselves. We started with Java, we know it well, and we like it. We also use good libraries written in C, C++, Go, Kotlin and JavaScript, and we call them from Java.

## What you can build in Java today

- **Servers:** the JVM, as always.
- **Web pages and CSS:** [luvml and luvs](#web-pages-and-css). You write HTML and CSS as Java code, and the compiler finds your typing mistakes.
- **Code that runs in the browser:** [luvtea](#browser-code). Your Java is compiled to JavaScript.
- **JavaFX screens in the browser:** [jfx2web](#javafx-screens-in-the-browser). JavaFX's components and look, as a normal web page.
- **Programs that use JavaScript libraries:** [ts2jso](#javascript-libraries). It generates Java classes for a JavaScript library, so you can call it from Java.
- **Native code, as fast as C:** [j2llvm](#native-code). It compiles Java to a small DLL.
- **Assembly, for the last bit of speed:** [j2asm](#assembly).
- **Programs that use C, C++ or Rust libraries:** [jextract](#c-c-and-rust-libraries). It generates Java classes for the library.
- **AI programs:** [qxotic](#ai-models) runs AI models inside your Java program, without Python.
- **Programs that calculate on the graphics card:** [j2llvm with Direct3D, or TornadoVM](#the-graphics-card).
- **Desktop and phone apps:** [JavaFX and MobileFX](#desktop-and-phone-apps).
- **One file that you give to your users:** [jr or GraalVM](#shipping-your-program).

We made luvml, luvs, luvtea, jfx2web, ts2jso, j2llvm, j2asm and jr. The other tools are made by other people. All of them are open source.

## Why it pays to stay with one language

**You become good at building software by repeating the same steps many times: write, try, fix, improve.** When you change the language, you lose much of that experience and start again as a beginner. It is like digging for water. If you dig ten holes of one metre, you find no water. If you dig one hole of ten metres, you do.

**Language hype pushes teams to do the opposite.** A manager reads that a famous company moved to Rust, and asks why the team still uses Java. The team starts a trial project in Rust. For months it works on the trial and not on the product. In many cases nobody has measured whether Java was the problem at all.

**Many successful systems stayed with their language.** Netflix runs its backend on Java. Many banks run on Java. FFmpeg, the video library that a great part of the world's video software uses, has been written in C for more than twenty years. All of them are improved every year, in the same language.

## Popular claims about other languages

The people quoted here are experts, and what they said is mostly right. The problem is what others made of it.

### "Any application that can be written in JavaScript, will eventually be written in JavaScript."

Jeff Atwood, 2007

- **True:** every browser runs JavaScript. Today almost every other language can be compiled to JavaScript or WebAssembly, so it runs in the browser too.
- **Often misunderstood as:** you must write web applications in JavaScript or TypeScript.
- **For Java developers:** you can write browser code in Java. Google does it as well. The part of Google Sheets that calculates your cells is written in Java and compiled for the browser. [Here is how you do it.](#browser-code)

### "Why Discord is switching from Go to Rust"

Discord, 2020

- **True:** Discord moved one of its services from Go to Rust. Go's garbage collector caused a short delay every few minutes, and Rust has no garbage collector.
- **Often misunderstood as:** languages with a garbage collector are too slow.
- **For Java developers:** Java lets you choose between several garbage collectors. One of them, ZGC, is built to pause your program for less than a millisecond. If a small part of your program must run without any garbage collector, you can [write that part in Java too](#native-code).

### "Rust Is The Future of JavaScript Infrastructure"

Lee Robinson, 2021

- **True:** many JavaScript tools were slow because they were written in JavaScript. New tools written in Rust or Go are many times faster.
- **Often misunderstood as:** good developer tools must be written in Rust.
- **For Java developers:** Java's own tools never had this problem. And the makers of TypeScript did not choose Rust for their new, faster compiler. They chose Go.

### "It's time to halt starting any new projects in C/C++ and use Rust for those scenarios where a non-GC language is required."

Mark Russinovich, CTO of Microsoft Azure, 2022

- **True:** programs in C and C++ often have memory errors, and attackers use them. Rust prevents most of these errors. The sentence recommends Rust for programs that cannot use a garbage collector.
- **Often misunderstood as:** all new software should be written in Rust.
- **For Java developers:** Java has prevented the same errors since 1995. In 2023 the American security agencies CISA and NSA, with partners from other countries, named six memory safe languages: C#, Go, Java, Python, Rust and Swift. If your manager asks about memory safety, you can show this list.

### "The hottest new programming language is English."

Andrej Karpathy, 2023. Jensen Huang, the head of NVIDIA, said something similar in 2024: "Nobody has to program ... the programming language is human."

- **True:** AI assistants now write a large part of the code.
- **Often misunderstood as:** you no longer need to know a programming language.
- **For Java developers:** you still have to read the code, test it and repair it. You do that best in the language you know best. AI assistants also [work well with Java](#ai-assistants-work-well-with-java).

### "AGI will be built with Python." "Rust."

Bojan Tunguz, and the answer by Elon Musk, 2023. The answer was seen 3.8 million times.

- **True:** most AI research is published with Python code. The fast parts under it are written in C++ and CUDA.
- **Often misunderstood as:** for AI you need Python, or soon Rust.
- **For Java developers:** you can [run AI models in Java](#ai-models) today, and you can call the same C++ libraries that Python calls.

### "Mojo can be 35,000 times faster than Python"

Modular, the company that makes Mojo, 2023

- **True:** Mojo is much faster than a simple loop in Python.
- **Often misunderstood as:** Mojo is thousands of times faster than any other language.
- **For Java developers:** Python developers do not use simple loops for calculations. They use the library NumPy. Compared with NumPy, the same example was about 154 times faster, and it used 32 threads. Java does not have the problem of slow loops, because the JVM compiles them to machine code.

### "Translating All C to Rust"

DARPA, the research agency of the American military, 2024

- **True:** this is the name of a research project. It tries to translate old C programs to Rust automatically.
- **Often misunderstood as:** all C programs will soon be replaced.
- **For Java developers:** nothing changes. Java calls a C library and a Rust library in the same way.

### "Rust is yet again the most admired programming language (72%)"

Stack Overflow, 2025

- **True:** 72% of the developers who use Rust want to keep using it.
- **Often misunderstood as:** most developers are moving to Rust.
- **For Java developers:** in the same survey 14.8% of the developers said that they use Rust, and 29.4% that they use Java.

### "AI leads TypeScript to #1"

GitHub, 2025

- **True:** TypeScript now has the most contributors on GitHub. One reason GitHub gives is that AI assistants work more reliably in languages with types.
- **Often misunderstood as:** you should switch to TypeScript.
- **For Java developers:** hype can give you stars on GitHub, but it does not help you reach your real goals: a finished product, satisfied users and a business that earns money. For that you need software that works and gets better with every version, and you can build it in Java. If you use AI assistants, you already have the advantage of types, because Java has them too. And Java is growing as well: it gained more than 100,000 contributors on GitHub in that year.

### "My goal is to eliminate every line of C and C++ from Microsoft by 2030."

Galen Hunt, engineer at Microsoft, 2025

- **True:** a team at Microsoft builds tools that translate code from one language to another.
- **Often misunderstood as:** Microsoft will rewrite Windows in Rust by 2030.
- **For Java developers:** a few days later the post was corrected. Windows is not being rewritten, and the work is a research project.

### "Rewriting Bun in Rust"

Jarred Sumner, the author of Bun, 2026

- **True:** Bun is a program that runs JavaScript. It was written in Zig, where the programmer has to manage the memory by hand, and that caused crashes. Rust prevents many of them. An AI translated the half a million lines of code in eleven days.
- **Often misunderstood as:** everybody should now let an AI rewrite their software in Rust.
- **For Java developers:** Bun was started in Zig in 2021, and five years later the whole program had to be translated. The author says that Zig made Bun possible, but in the long run it was perhaps not the best choice. And in a few years there may be a language that is better than Rust. Bun could afford this change because it belongs to Anthropic, a large AI company: at normal prices the AI alone would have cost about 165,000 dollars. Most teams do not have the time or the money to write their whole program again.
- **Java works differently: the language improves, and your existing program improves with it.** With a new JDK you got ZGC, the garbage collector with very short pauses, and FFM, with which you call C libraries without writing C. Project Valhalla, which makes small objects faster, is coming as a preview in JDK 28. With j2llvm and j2asm you can now also write native code and assembly. For none of these do you have to write your program again. The JVM also manages the memory for you, so you never had the problem that Bun had.

**None of these claims means that you have to learn a new language.**

## Change as little as you can

**Good teams do not change their language without a strong reason.** When they have to change something, they keep as much as possible.

- **TypeScript:** Microsoft needed a faster compiler for TypeScript. The team did not design a new one. They translated the old code to Go and kept its structure, because Go was similar enough. They had tried Rust first, but for Rust they would have had to redesign the program.
- **Bun:** the new code in Rust has the same structure as the old code in Zig, and it has to pass the same tests.
- **Google Sheets:** the part that calculates was written in Java in 2006. At first it ran on Google's servers. Today it runs in your browser. It is still Java.

So before you change your language, ask four questions:

1. Which problem do our users really have?
2. Did we measure where it comes from?
3. Can we solve it by changing one part of the program?
4. Is there a library that already solves it? We can call it from Java, whatever language it is written in.

**Many famous choices of a language were accidents.** That is why it is not useful to argue about which language is the best.

- **JavaScript:** the browser company Netscape hired Brendan Eich to put the language Scheme into its browser. Then Netscape made a deal with Sun, the maker of Java, and the new language had to look like Java. The first version was written in ten days.
- **Python for AI:** PyTorch is one of the most used AI libraries for Python. It grew out of Torch, and Torch was used with the language Lua, not Python.
- **Go for Kubernetes:** the first version of Kubernetes was written in Java. The team then wrote it again in Go.
- **Zig for Bun:** the author found the manual of Zig on the website Hacker News, read it and liked it.
- **Java, for us:** it was simply the language we learned first. One of our own apps uses a Go library, because that library is well maintained and does the job.

## People often praise a language when they mean its workflow

**Python is popular in research because of Jupyter notebooks and its libraries.** In a notebook you write a few lines, run them, see a chart, change one line and run it again. This is an excellent way to try out ideas. Python is also easy to read, and a few lines are enough to start a very large calculation.

**The calculation itself is done by libraries written in C, C++ and CUDA,** for example NumPy and PyTorch. Python only calls them, and it does this job very well. Another language could have had this place too. But when researchers needed a simple language for their notebooks and libraries, Python was there. Today everybody in research uses it, and that is a good reason to use it for this work.

It is the same with other languages. JavaScript developers like that the page changes as soon as they save a file. Rust developers like `cargo`, one command that downloads libraries, builds the program and runs the tests.

**Java once had a bad workflow.** In the years of J2EE you had to write long XML files and restart a large server to see one change. Many people said that Java was bad. Then Spring made the work much simpler. The language Java was still the same. Only the workflow was better.

Today Java has all of these workflows:

- **Try out one line:** `jshell`, which is part of the JDK.
- **Notebooks:** [JJava](https://github.com/dflib/jjava) lets you write Java in a Jupyter notebook.
- **Run a single file without a project:** `java Hello.java`. If the file needs a library, use [JBang](https://www.jbang.dev).
- **Save a file and see the page change:** `mvn luvtea:dev`.
- **Change a method while the program is running:** every Java debugger can do this.

This is a complete program in Java today:

```java
void main() {
    IO.println("Hello");
}
```

## Java is fast

People mean different things when they say that a language is fast. Java does well in all of them.

- **How fast you write a program:** you are fastest in the language you know best.
- **How fast you see a change:** when you save a file, a web page is rebuilt in about 0.8 seconds with `mvn luvtea:dev`. A native library takes about 0.3 seconds when the compiler is already loaded. A command that keeps it loaded is planned.
- **How early you find a mistake:** the Java compiler finds a wrong name in your HTML, in your CSS and in a call to a C or JavaScript library, before the program runs.
- **How fast the program runs:** the JVM compiles your program to machine code. If you need native code, j2llvm is as fast as C or up to 5% slower. One example: converting the colours of a video frame takes 0.485 milliseconds in Java, 0.485 in C and 0.463 in Rust. [All measurements are here.](https://github.com/j2native/j2llvm#the-experiments)

## AI assistants work well with Java

**We tested whether an AI assistant can work with Java in every part of a program.** We wrote the same small program completely in Java, and again in TypeScript and Rust. It has a web page, a server, native code and some assembly. Then Claude built the program, changed it and repaired it, many times, and we checked every result with hidden tests.

- **The results were right.** In Java 35 of 36 results passed all tests. In TypeScript and Rust 36 of 36 did.
- **Claude learned our libraries quickly.** AI models have seen millions of TypeScript and Rust programs, but they had never seen luvtea or j2asm. A guide of 800 words was enough.
- **Claude did not make more mistakes in Java.** It made 24 compile errors in Java, and 25 in TypeScript and Rust.
- **Java needed less code in one important case.** The same formula was needed in the native code and in the browser. In Java the browser code calls the existing method. In TypeScript and Rust the formula had to be written twice, so later you have to change it in two places.

We also improve our libraries for AI assistants. We let a small AI model guess the method names in luvs, our CSS library. When it guessed a different name, we changed the library. Before that the model wrote 5 of 30 examples correctly, and afterwards 29 of 30. We will do the same for luvtea and j2asm.

## How to do it, with code

We compiled and ran the examples for web pages, browser code and native code for this page. The other examples are from the documentation of each project.

### Web pages and CSS

[luvml](https://github.com/luvml/luvml) is for HTML, and [luvs](https://github.com/luvml/luvs) is for CSS. Both are released, and both work on the server and in the browser. They know every HTML element, every HTML attribute and about 680 CSS properties.

```java
enum Styles implements CssClass {
    tasks, done;

    static CssRules sheet() {
        return rules(
            tasks.____(display(GRID), gap(px(8))),
            done.____(color("#888"), text_decoration(LINE_THROUGH)));
    }
}

static Frag_I<?> taskList(List<Task> list) {
    return ul(class_(tasks),
        frags(list.stream().map(t ->
            li(if_(t.done(), () -> class_(done)), t.name()))));
}
```

If you rename `done` in your IDE, it changes in the CSS and in the HTML.

### Browser code

[luvtea](https://github.com/luvml/luvtea) runs luvml pages in the browser. It uses [TeaVM](https://teavm.org), which has compiled Java to JavaScript since 2013. luvtea is still young.

```java
public class Tasks {
    final List<String> open = new ArrayList<>(List.of("Write", "Test"));

    Frag_I<?> view() {
        return div(class_(tasks),
            frags(open.stream().map(name ->
                button(onclick(() -> open.remove(name)), "Done: " + name))),
            p(open.size() + " left"));
    }

    public static void main(String[] args) {
        App.mount(Window.current().getDocument().getElementById("app"), new Tasks()::view);
    }
}
```

When you click a button, the task is removed from the list and the page is updated. The JavaScript file for this example is 25 KB, compressed. With `mvn luvtea:dev` the browser reloads the page each time you save a file.

### JavaScript libraries

[ts2jso](https://github.com/teavmfans/ts2jso) generates Java classes for a JavaScript library. It reads the TypeScript declarations that almost every JavaScript library has. This example uses ProseMirror, a well-known library for text editors:

```java
Command hello = (state, dispatch, view) -> {
    if (dispatch != null) dispatch.call(state.tr().insertText("Hello"));
    return true;
};
var keys = JSRecord.<JSFunction>create().put("Mod-z", Command.js(undo())).put("Mod-h", Command.js(hello));
var state = EditorState.create(EditorStateConfig.create().schema(schema()).plugins(JSArray.of(history(), keymap(keys), keymap(baseKeymap()))));
var view = new EditorView(place, DirectEditorProps.create().state(state));
```

- **Cloudflare Workers:** 99.5% of the declarations work in Java. We used them to rewrite a real Cloudflare Worker from TypeScript to Java. It passes the same 35 tests and is in daily use.
- **ProseMirror:** 98% of the declarations work in Java. The rest is private and not meant to be used. A [complete editor](https://github.com/teavmfans/bindings/tree/main/examples/prosemirror-editor) needs 120 lines of Java.
- **Next:** libraries with more than one declaration file, and then the most popular libraries one after the other. ts2jso already reads 2,394 real declaration files without an error. For Scala the same method already works for [thousands of libraries](https://scalablytyped.org).

### One program on the desktop and in the browser

**[prosefx](https://github.com/prosefx), our text editor for the desktop, also runs in the browser, with the same Java classes.** prosefx is built on ProseMirror, which was written for the browser in JavaScript. Atlassian translated ProseMirror to Kotlin, so that it runs on the JVM, and prosefx uses that version. In December 2026 we compiled prosefx to JavaScript. We did not change the part that edits the text. We only wrote a new user interface for the browser, 400 lines, because the desktop version uses JavaFX. We then made 3,000 random edits on the JVM and in JavaScript, and the results were identical.

So you can write a program in Java for the desktop and later bring it to the browser, without writing it again.

### JavaFX screens in the browser

**[jfx2web](https://github.com/jfx2web) brings JavaFX's components and look to the browser.** The names, the properties and the bindings are JavaFX's. Each control is normal HTML inside, and TeaVM compiles your Java to JavaScript.

```java
var name = new TextField();
var hello = new Button("Say hello");
hello.disableProperty().bind(name.textProperty().isEmpty());
hello.setOnAction(e -> greeting.setText("Hello, " + name.getText()));
```

JavaFX has a demo app, Ensemble, with 136 samples. 128 of them run on [our demo site](https://jfx2web.github.io/ensemble/), each with its source. We changed only their imports and the way they find their files. A small page is 96 KB, compressed.

It is version 0.1 and not on Maven Central yet, and we have tested it only in Chrome. There is no 3D and no FXML. You move your app screen by screen. If you need the same JavaFX application on every platform, look at [WebFX](https://webfx.dev), which inspired us.

### Native code

[j2llvm](https://github.com/j2native/j2llvm) compiles Java to small native libraries. It uses LLVM, like C and Rust. It works, but it is still an experiment and there is no release yet.

```java
public final class Pixels {
    /** Normal Java. The browser code can call this method too. */
    public static int adjust(int value, int brightness) {
        return Math.max(0, Math.min(255, value + brightness * 255 / 100));
    }

    @Export(name = "brighten")
    static void brighten(Address rgba, int pixels, int brightness) {
        for (int i = 0; i < pixels * 4; i++)
            if (i % 4 != 3)
                rgba.add(i).putByte((byte) adjust(rgba.add(i).getByte() & 255, brightness));
    }
}
```

This makes a picture brighter. The library is 2,560 bytes. It contains no garbage collector and no runtime. You can run and debug the same code on the JVM first, and the result is the same. j2llvm can also compile a complete program: our launcher [jr](https://github.com/jarrunner/jr) has 117 Java files and becomes one file of 281,600 bytes.

The compiler runs on Windows and on Linux. On both it builds libraries for Windows and Linux, for Intel, AMD and ARM processors. macOS comes next.

### Assembly

[j2asm](https://github.com/j2native/j2asm) lets you write assembly as Java code. Before your code runs, it checks that every memory access is safe. It works, and it is also an experiment.

```java
var jit = new Jit();
var add = jit.link(fn(int64(), int64(), retI64, (x, y) -> code(
    block(mov(RAX, x), add(RAX, y)).ret())));

add.call(40L, 2L);   // 42
```

You will rarely need assembly. Try the Vector API of the JDK first.

### C, C++ and Rust libraries

[jextract](https://github.com/openjdk/jextract) is made by the OpenJDK project. It reads the C header file of a library and generates Java classes for it. One call costs about 12 nanoseconds on our laptop. We use FFmpeg, ONNX Runtime and LLVM from Java in this way or with a Java library. This example turns speech into text with a C++ library:

```java
try (var model = WhisperModel.load("ggml-medium.bin");
     var context = model.createContext()) {

    var params = FullParams.createDefault().withLanguage("en").withCpuThreads(4);

    for (var segment : context.transcribeFile("audio.wav", params))
        System.out.println(segment.text());
}
```

The library is [Whisper by Const-me](https://github.com/Const-me/Whisper), and we made [the Java classes](https://github.com/xyz-jphil/xyz-jphil-const-me-whisper-ffm) for it. The usual way to run Whisper on a graphics card needs 9.63 GB of PyTorch and CUDA. This library is only 431 KB. It uses Direct3D, which is part of Windows, so it works with graphics cards of every brand. Its author measured 19 seconds for a recording that took 45 seconds with PyTorch.

### AI models

[qxotic](https://github.com/qxoticai/qxotic) runs AI models inside your Java program. It can chat, recognise images and speech, and more. You need no Python and no extra server. Its makers measured that it reads your question twice as fast as `llama.cpp`, the best-known program for this, and writes the answer at the same speed.

```java
try (var model = JinferChatModel.builder()
        .model("LiquidAI/LFM2.5-350M-GGUF:Q8_0")
        .build()) {
    IO.println(model.chat("Explain why 'it works on my machine' is finally a feature."));
}
```

If you need Python code in your Java program, [GraalPy](https://github.com/oracle/graalpython) runs Python on the JVM.

### The graphics card

**You can calculate on the graphics card from plain Java, without CUDA.** We wrote a Java program that uses Direct3D, the same way as the Whisper library above, and compiled it with j2llvm to a file of 12 KB. It multiplied two large matrices on an AMD graphics card in about 3 milliseconds, and all 262,144 results were right. This is the main calculation in a speech or language model. Only the four lines that run on the card itself are written in Direct3D's own language. So a library like Whisper can now be written in Java.

**With [TornadoVM](https://www.tornadovm.org) the code that runs on the card is Java too.** It supports NVIDIA, AMD, Intel and Apple:

```java
void matmul(Matrix2DFloat A, Matrix2DFloat B, Matrix2DFloat C, int size) {
    for (@Parallel int i = 0; i < size; i++) {
        for (@Parallel int j = 0; j < size; j++) {
            float sum = 0f;
            for (int k = 0; k < size; k++)
                sum += A.get(i, k) * B.get(k, j);
            C.set(i, j, sum);
        }
    }
}
```

The OpenJDK project is working on its own solution, called [HAT](https://github.com/openjdk/babylon/tree/code-reflection/hat).

### Desktop and phone apps

For the desktop there is [JavaFX](https://openjfx.io). Our library [luvjfx](https://github.com/luvml/luvjfx) makes the code for a window shorter:

```java
var form = vbox().styleClass("form").spacing(8).padding(16).nodes(
    label("Name"),
    textField().promptText("Your name"),
    button("OK").defaultButton(true)
);
```

For phones there is [MobileFX](https://github.com/HebiRobotics/mobilefx) by HEBI Robotics. You write one JavaFX app, and it runs on Android and on iPhones. It looks like a normal app on both, and it draws up to 120 frames per second. It is a beta version.

### Shipping your program

[jr](https://github.com/jarrunner/jr) gives your Java program its own exe file for Windows or its own app for the Mac. If the user has no Java, jr downloads it. [GraalVM](https://www.graalvm.org) compiles a complete Java application to one native file that needs no Java at all.

## When should you use another language?

- **When a good library already exists.** Use it, whether it is written in Rust, C, C++, Go or any other language. Call it from Java.
- **When you want to explore data or try out a new AI model.** Use Python in a notebook. Most examples on the internet are made for it.
- **When your web page needs only a few lines of script.** Write them in JavaScript.
- **Almost never for new native code.** You can write it in Java, on the JVM or with j2llvm. So far we have not had a single case in which we needed to write Rust. If you have such a case, write that part in Rust. One example could be native code in which many threads share the same memory. We expect this in less than 1% of all cases.

The rest of your program stays in Java.

## What you find in this organisation

- [guidelines-java](https://github.com/javafanboys/guidelines-java): rules and tips for writing Java with AI assistants. You can give these files to your assistant.
- [guidelines-coding](https://github.com/javafanboys/guidelines-coding): the same for programming in general.

Our tools are in these organisations: [j2native](https://github.com/j2native) (native code), [luvml](https://github.com/luvml) (web pages, CSS and windows), [jfx2web](https://github.com/jfx2web) (JavaFX in the browser), [teavmfans](https://github.com/teavmfans) (JavaScript libraries), [jarrunner](https://github.com/jarrunner) (shipping programs), [prosefx](https://github.com/prosefx) (text editor) and [littlejlib](https://github.com/littlejlib) (small tools).

Did we get something wrong, or do you know a better example? Please open an issue.

## Sources

**The quotes**

- Jeff Atwood, [The Principle of Least Power](https://blog.codinghorror.com/the-principle-of-least-power/), 2007
- Discord, [Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust), 2020
- Lee Robinson, [Rust Is Eating JavaScript](https://leerob.com/rust), first published in 2021 as "Rust Is The Future of JavaScript Infrastructure"
- Mark Russinovich, 19 September 2022, as reported by [The Register](https://www.theregister.com/2022/09/20/rust_microsoft_c/); and on Microsoft's own tools in 2026, [Windows Report](https://windowsreport.com/microsoft-is-rewriting-sysmon-in-rust-with-agentic-ai-and-more-sysinternals-tools-are-next/)
- Andrej Karpathy, 24 January 2023, checked by [Quote Investigator](https://quoteinvestigator.com/2024/10/20/hottest-program/)
- Jensen Huang at the [World Governments Summit](https://blogs.nvidia.com/blog/world-governments-summit/), 2024
- "AGI will be built with Python" and the answer, April 2023, reported by [Genbeta](https://www.genbeta.com/desarrollo/que-rust-que-elon-musk-piensa-que-sera-lenguaje-que-crearemos-ia-general)
- Modular, [How Mojo gets a 35,000x speedup over Python](https://web.archive.org/web/20240117081431/https://www.modular.com/blog/how-mojo-gets-a-35-000x-speedup-over-python-part-1), 2023, archived; [the test against NumPy](https://jmkopper.github.io/posts/2023/05/mojo-julia)
- DARPA, [Translating All C to Rust](https://www.darpa.mil/research/programs/translating-all-c-to-rust), 2024
- [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/2025/technology/)
- GitHub, [Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)
- Galen Hunt's post and its correction, December 2025, in [The Register](https://www.theregister.com/2025/12/24/microsoft_rust_codebase_migration)
- Jarred Sumner, [Rewriting Bun in Rust](https://bun.com/blog/bun-in-rust), 2026

**Other facts**

- Google Sheets, from Java to JavaScript to WebAssembly: [web.dev](https://web.dev/case-studies/google-sheets-wasmgc)
- Netflix and Java: [InfoQ](https://www.infoq.com/presentations/netflix-java)
- The six memory safe languages: [NSA, December 2023](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3608324/us-and-international-partners-issue-recommendations-to-secure-software-products)
- ZGC's goals: [JEP 439](https://openjdk.org/jeps/439)
- Project Valhalla in JDK 28: [InfoQ](https://www.infoq.com/news/2026/08/jep401-value-objects-preview)
- TypeScript in Go: [the announcement of TypeScript 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), and [why not Rust](https://thenewstack.io/microsoft-typescript-devs-explain-why-they-chose-go-over-rust-c/)
- JavaScript's first ten days: [Brendan Eich in The New Stack](https://thenewstack.io/brendan-eich-on-creating-javascript-in-10-days-and-what-hed-do-differently-today/)
- From Torch to PyTorch: [Soumith Chintala](https://soumith.ch/posts/2023/12/pytorch-design-origins/)
- The Java prototype of Kubernetes: [Joe Beda](https://kubernetes.io/blog/2018/06/06/4-years-of-k8s/)
- How Spring began: [spring.io](https://spring.io/blog/2006/11/09/spring-framework-the-origins-of-a-project-and-a-name/)

Java is a trademark of Oracle. This is a page by people who like it, and is not affiliated with anybody named here.
