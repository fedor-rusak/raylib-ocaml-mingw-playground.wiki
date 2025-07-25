## Why additional setup is needed for project?

Compilers for OCaml and C are not installed by default (as other useful tools) so additional steps needed to be able to just build project.

## Why Windows 10?

I associate Windows with Steam, Games, DirectX and proper support for GPU drivers. And I also think that people who start experimenting with programming usually have Windows OS installed.

## Is Windows 10 the best choice?

I would describe Windows as one of the most popular and sort of user-friendly Operating Systems.

Yet I am fully aware that some libraries, technologies are pain when using it.

There is no ideal choice so any choice has its downsides.

## What we would need first?

Be ready to run commands through powershell. It is sort of old-school/unix-bash-like way that is really helpful if you want to **AVOID** full Visual Studio installation.

Definitely install Windows Terminal from [Microsoft Store](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US).

It is a better way to open multiple powershell instances.

## Ocaml and Mingw?

Yes. I dislike Visual Studio approach to development with GUI heavy settings and obscure menus. I am not an expert but I have decided to try using C compiler that is installed along standard OCaml installation.

To install OCaml you need to install (using special method!) [OPAM](https://opam.ocaml.org/). This utility allows to track which version of compiler you use plus it helps install OCaml dependencies.

Special modern way to install OPAM is through powershell/windows-terminal with command `winget install opam`. At this step you will be ready to initialize OCaml environment on your Windows machine.

## Initialize OPAM

You need to learn what is ENVIRONMENT VARIABLE for Windows as it is required to install OPAM in specific folder. Create one with name **OPAMROOT** with value like "D:\opam" to know exactly where OCaml/MinGW specific files are kept.

Once your variable is set you should open new terminal windows and try command `$env:OPAMROOT` to see that variable works as expected.

If everything is ok you can proceed to run command `opam init`. Press enter to use [Cygwin](https://www.cygwin.com/) installation managed by OPAM. And if network works correctly you would see that additional Cygwin installation is happening.

After downloading compiler and source code for necessary libraries compilation will happen so it may take some time depending on your CPU.

And finally you will see message that some aliases are missing for specific version of OCaml compiler and you need to run additional commands to fix this.

OPAM creates "switch" named default and through processing `opam env` results you can setup powershell for actual usage. Full command is:
` (& opam env --switch=default) -split '\r?\n' | ForEach-Object { Invoke-Expression $_ }`

## Can I run opam env processing for each new powershell instance automatically?

You can add OPAM-specific commands in [Powershell Profile](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-7.5&viewFallbackFrom=powershell-7.2#the-profile-files) and they will be executed every time you start your powershell. Neat!

## Don't forget to customize font and theme for Windows Terimnal

While direct powershell has poor font rendering Windows Terminal allows customizing font and font size and you can change theme from Dark to Light and etc.

Make it look pleasant as you will probably spend some time looking at command results in terminal/powershell.