# The Premise Language

Premise is both a programming language and a platform. The Premise Abstract Machine (PAM) provides a REPL, compiler, module system, integrated knowledge-base, and a multi-tasking runtime supporting distributed agency via messaging across varied internet protocols.

## COPYRIGHT

Copyright(c) 2013-2027 SubThought Corporation. All Rights Reserved.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

IN NO EVENT SHALL THE AUTHOR(S) OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE, ITS USE, OR OTHER DEALINGS IN THE SOFTWARE.

## DISCLAIMER

The installation package, applications, source code examples, and user documentation and specifications are provided as is, without warranty of any kind, neither expressed nor implied that the applications, and source code examples work or are fit for a particular purpose. The authors and publisher, and creators assume no responsibility or liability for damages or losses, neither incidental nor consequential, incurred as a result of using the provided specifications or source code, up to and including loss of business, injury, or death.

Furthermore, the consequences of creating an artificial intelligence are unpredictable and unforeseeable and the user or developer assumes any and all responsibilities and associated risks if they undertake such an endeavor. The user of this software holds harmless SubThought Corporation and its associates from any and all liability.

## Getting Started

To use the Premise Language, download the Premise executable to a folder on your computer, then extract the file using standard decompression software.

To run the Premise evaluator, type the following at your operating system command line:

```
premise
```

Example:

```
C:\Program Files\subthought\3.4\premise> premise
[Premise :Version {3 4 0} :Build "20261211.2000" :OS "Windows 11" :Edition Community]

Enter expressions then press the [Enter] key twice. Type (grok "path/file") to read a
file. For general information type (about), (copyright), (license). For general help
type (help). To see help on a specific function use (modules), (function module),
then (help function). Use [Page Up] and [Page Down] to scroll through prior entries.
Type (bye) to exit.

Email premise.ai@gmail.com for support.

> (copyright)

.: "Copyright (c) 2013-2027 SubThought Corporation, All Rights Reserved."

>
```

To run a program, name its file on the command line:

```
C:\Program Files\subthought\3.4\premise> premise ./try/hello.theory
Hello World !!

C:\Program Files\subthought\3.4\premise>
```

Premise groks the file, runs it to completion, and exits — either when all processes are done or when the source reaches (bye). The same can be written with command line options:

```
C:\Program Files\subthought\3.4\premise> premise --grok "./try/hello.theory" --repl no
Hello World !!

C:\Program Files\subthought\3.4\premise>
```

## Command Line Options

```
url
        Reads and evaluates the contents of the url, then exits when the
        work is done or the source reaches (bye). Given first on the
        line, it stands for --grok url --repl no.

--help
        Displays the usage man page and exits.

--version
        Prints the Premise version banner and exits.

--home url
        Designates the folder holding the premise executable. The lib/,
        cfg/, ../providers and all other folders are found from there.
        The default is the folder beside the executable.

--work url
        Designates the workspace folder, where logs, knowledge, settings
        and results are written. Without it, PREMISE_WORKSPACE, then
        workspace/ beside premise/, then the user's data folder.

--daicho url
        Designates the configuration to load. The default is
        ./cfg/premise.daicho under the home folder. A relative path is
        read against the home folder.

--grammar url
        Starts Premise with the grimoire at the url, rooted or relative to
        the home folder, in place of home://cfg/premise.grimoire.

--repl yes | no
        If no, processes the command line and exits.
        If yes (default), displays the read evaluate print loop (REPL) console.

--eval "expression"
        Evaluates the expression in double quotes and emits the result.

--grok url
        Reads and evaluates the contents of the url.

--use url
        Attaches to a knowledge base for the session.

--serve url
        Serves Premise at a url instead of the command line.
        (exit) ends a session, while (bye) stops Premise.

--incept yes | no
        Writes the prompt before each input. no is default.
        Only with --serve or piped input.

--ergo yes | no
        Writes the mark before each result. no is default.
        Only with --serve or piped input.

--banner yes | no
        Writes the banner and help as a session begins. yes is default.
        Only with --serve or piped input.

--langserve user | url
        Serves the Premise language to an editor: user over standard
        input and output, or a tcp:// url on that port.
        Not with --repl, --serve, --incept, --ergo or --banner.

--kernel protocol where
        Evaluates a notebook's cells as its kernel: jupyter and its
        connection file, polyglot and user over standard input and output,
        or nrepl or swank and a tcp:// url.
        Not with --repl, --serve, --incept, --ergo, --banner or --langserve.

--certificate "path.pfx"
        The machine's certificate, presented to tls:// and https:// clients
        and to the agency's peers. A relative path is read against the
        home folder.

--logging yes | no
        Toggles session logging. yes is default.

--debugging yes | no
        Toggles diagnostic logging. no is default.

--agentic yes | no
        Enables agentic mode. no is default.

--port N
        Base port for the agency tasks: Concierge N, Envoy N+1,
        Messenger N+2, Liaison N+3. 2335 is default.

--name literal
        The agency name. Required with --agentic yes.

--join url
        The address of an agency already in the syndicate. Omit it to
        found a new syndicate.

--skills "s1 s2"
        The agency's skills, separated by spaces.

--watch
        Runs Premise under a restarter in case the heartbeat stops.

--pulse file
        The file the heartbeat is written to. --watch defaults the name to
        premise_YYYY-MM-DD-HHMM-SS-mmmm.pulse in the temporary folder.
        Without --watch or --pulse no heartbeat is written.
```

## Installation Folder Layout

```
[Applications]/              ← platform application folder
 │
 └── subthought/             ← company folder
      │
      └── premise/           ← application
           │
           └── 3.4/          ← installation folder (install://)
                │
                ├── premise/          ← premise[.exe], the home folder (home://)
                │    ├── cfg/         ← premise.daicho (settings), premise.grimoire (grammar)
                │    ├── doc/         ← documentation
                │    ├── etc/
                │    │    └── docker/ ← docker files
                │    ├── lib/         ← foundation modules: Apex, Base, IO, KB, Math, Peer, Rules, Tasks, User
                │    │    ├── apex/   ← apex.help, apex.module
                │    │    ├── ...     ← other modules
                │    │    └── user/   ← user.help, user.module
                │    ├── qed/         ← test suites
                │    │    ├── apex/   ← apex.suites
                │    │    ├── ...     ← other suites
                │    │    └── user/   ← user.suites
                │    └── try/         ← example code
                │
                ├── providers/        ← extensions and plugins (extras://)
                │    ├── arg/         ← localization files
                │    ├── dil/         ← transpiler language grammars
                │    ├── pkg/         ← database, knowledge base, solver and LLM adapters
                │    └── zip/         ← compressed installation files
                │
                └── workspace/        ← user data folder (work://)
                     ├── cfg/         ← premise.daicho (settings)
                     ├── etc/
                     │    └── ssl/<domain>/   ← ssl certificates per domain
                     ├── log/         ← session logs
                     ├── ken/         ← local knowledge bases: gnosis checkpoints and backups
                     ├── res/         ← results and output
                     │    ├── dumps/  ← dumped files
                     │    ├── saved/  ← saved files
                     │    └── tests/  ← test suite results
                     └── usr/<who>/   ← source code folders per user
```

## Configuration

To configure itself, Premise reads the premise.daicho file in the cfg/ subfolder of the home folder, or the file named by the --daicho flag, and stops if it is missing or cannot be read. A copy is kept in the workspace's cfg/ folder. The word daicho comes from the Japanese 台帳, meaning register or ledger. The grammar is read from premise.grimoire in the same folder, or from the file named by --grammar.

The home folder holds what Premise is shipped with and is not written to: its configuration, its library, its samples, its suites and its manual. The workspace holds everything Premise writes, and its folders are made when Premise first starts. A default folder is changed by writing it into the [Folders] section of premise.daicho:

```
[Folders
  :Samples      "./try/"               ; Sample programs.
  :Logging      "./log/"               ; Session logs, rotated as they grow.
  :Library      "./lib/"               ; The foundation modules and their help.
  :Providers    "../providers/"        ; Adapter sources. Beside the home folder.
  :Veda         "./ken/"               ; Local knowledge bases, and the veda files.
  :Suites       "./qed/"               ; Test suites, a folder per module.
  :Manual       "./doc/"               ; Documentation.
  :Tests        "./res/tests/"         ; Results of module certification testing.
  :Save         "./res/saved/"         ; Default save for a module, theory, package.
  :Dumps        "./res/dumps/"         ; Default write folder for a knowledge base.
  :User         "./usr/"               ; Source code folders, one per user.
  :Certificates "./etc/ssl/"           ; Certificates, a folder per site.
  :Config       "cfg"                  ; Configuration, grimoires, etc.
  :Package      "../providers/pkg/"    ; Extras: database, solvers and LLM adapters.
  :Linguae      "../providers/dil/"    ; Transpiler language grammars.
  :Argots       "../providers/arg/"    ; Localization files.
]
```

## URLs and Schemes

Premise names a file, a folder or an endpoint by a url: a scheme, then ://, then the rest of the address. Some schemes name a folder of Premise's own, so a program can name its files without knowing where Premise is installed, as in (grok "home://try/mandelbrot.theory").

| Scheme      | Folder               | Daicho entry            | Description                             |
|-------------|----------------------|-------------------------|-----------------------------------------|
| install://  | 3.4/                 | —                       | The installation                        |
| home://     | 3.4/premise/         | [Machine :Home]         | Premise's own folder                    |
| work://     | 3.4/workspace/       | —                       | The workspace                           |
| launch://   | The current folder   | —                       | The folder Premise was started from     |
| extras://   | 3.4/providers/       | [Folders :Providers]    | The providers                           |
| package://  | providers/pkg/       | [Folders :Package]      | Packages and their adapters             |
| lingua://   | providers/dil/       | [Folders :Linguae]      | Language grammars and grimoires         |
| argots://   | providers/arg/       | [Folders :Argots]       | Argots and glosses, one folder per locale |
| logs://     | workspace/log/       | [Folders :Logging]      | Session logs                            |
| veda://     | workspace/ken/       | [Folders :Veda]         | Local knowledge bases and veda files    |
| user://     | workspace/usr/       | [Folders :User]         | Source folders, one per user            |
| cert://     | workspace/etc/ssl/   | [Folders :Certificates] | Certificates, a folder per site         |
| dump://     | workspace/res/dumps/ | [Folders :Dumps]        | What a knowledge base is written to     |
| save://     | workspace/res/saved/ | [Folders :Save]         | What save writes by default             |
| test://     | workspace/res/tests/ | [Folders :Tests]        | What certify writes                     |

The installation is PREMISE_INSTALL, or the folder above home. The workspace is --work, or PREMISE_WORKSPACE. The home is --home, or PREMISE_HOME, and PREMISE_EXTRAS, when it is set, takes the place of [Folders :Providers].

See the user manual for more details.

## Locales

The REPL can be used in the language you work in. Its locale decides the names of the functions you type, the help that (help) shows, and the words the REPL returns. A locale is named by its three-letter ISO 639-3 code, such as eng for English, spa for Spanish or cmn for Mandarin Chinese.

The locales Premise offers are listed in the Languages section of cfg/locales.daicho, and setting reads them:

```
> (setting Locales Languages :Every)
.: {eng cmn hin spa arb fra ben por ind urd rus deu jpn pcm mar vie tel swa hau kor tam yor amh orm tir nav san heb tur pnb tgl pes tha cre}
```

option reads and switches the session's locale. Under a locale the REPL reads that locale's words for Premise's names, and English as well, so each switch below is typed in the words of the locale it switches from: Mandarin Chinese, Hindi, Spanish, Arabic, Hebrew and Navajo, then back to English.

```
> (option locale)
.: eng

> (option locale cmn)
.: cmn

> (选项 语言区域 hin)
.: hin

> (विकल्प भाषा_क्षेत्र spa)
.: spa

> (opción idioma arb)
.: arb

                                      (heb خيار لغة_محلية) <
                                                      heb :.

                                     (nav אפשרות אזור_שפה) <
                                                      nav :.

> (tʼáá_bóhólníihii bizaad eng)
.: eng
```

The first switch to a locale reads its .argot and .gloss files from providers/arg/ under its code. (option locales) lists the locales loaded so far, and (option locales clear) lets go of those no task is using. Each session keeps its own locale, and a task it starts takes the same one. To start in another locale, write it as :Locale in the [Defaults] section of workspace/cfg/premise.daicho.

## What's New in 3.4

Beat — an unsigned 128-bit ordinal time value, written \@b{n}, for a position in a narrative sequence or a musical piece. A beat combines and compares only with another beat; convert a number with (beat n) first.

%% (script) — performs many operating system commands in one shell, so a directory change, an exported variable, or an activated environment persists from one command to the next. Execution stops at the first command returning a non-zero result.

Bare url on the command line — premise file.theory groks the file and exits, without entering the REPL.

--version — prints the version banner and exits.

Three folders — an installation is laid out as premise/, providers/ and workspace/: what Premise ships with, its adapters, and everything it writes. Folder schemes such as home://, work:// and extras:// name them wherever Premise is installed.

Agency — --agentic, --name, --port, --join and --skills start the machine as a named agency that founds or joins a syndicate of peers.

Editors and notebooks — --langserve serves the Premise language to an editor, and --kernel evaluates a notebook's cells as a jupyter, polyglot, nrepl or swank kernel.

Serving — --serve serves Premise at a url, with --incept, --ergo and --banner for a session's prompt, result mark and banner, and --certificate for tls:// and https://.

Providers — database, knowledge base, language model and problem engine adapters, installed under providers/pkg/.

Hypolingua 1.0 — the request and answer language Premise speaks with planners, solvers and provers, specified in the appendix of the user manual.

## CONTACT

For comments on the SubThought Premise Language contact: premise.ai@gmail.com

For electronic inquiries or permissions contact: subthought@hotmail.com.

by mail: SubThought Corporation, 311 N. Robertson Blvd #301, Beverly Hills, CA 90211 USA

To report issues, problems, or bugs with the software, please email premise.ai@gmail.com.

We will do our best to respond in a timely fashion.

Watch this space for important updates: https://github.com/subthought/Premise

Copyright(c) 2013-2027 SubThought Corporation. All Rights Reserved.

---- end of document ----
