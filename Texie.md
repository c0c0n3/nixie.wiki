> Nixie's own Tex environment.

Nixie comes with a fairly complete TeX environment but still as lightweight
as possible. You can also use it and tweak it to your liking outside
of Nixie through the Nixie Flake. Read the `pkgs.tex.env` docs for
the full story. Down below you can find some typical usage examples.


### TeX shell

Sometimes you just need to be able to work on a LaTeX doc quick-quick
chop-chop. Since the Nixie Flake provides a fairly complete TeX env,
you can instantiate it on the fly with Nix shell as shown below.

```bash
$ nix shell github:c0c0n3/nixie#tex

$ cat > doc.tex
\documentclass{article}
\begin{document}
  \Huge Howzit!
\end{document}
^D

$ lualatex doc.tex
```

You should get a `doc.pdf` file with a South African greeting.


### Custom TeX environment

Keep in mind the default TeX derivation in the Nixie Flake includes
alot of TeX packages but not all the TeX packages known to man. So
you might need to add some extra packages to be able to edit your
doc—that's especially true when it comes to TeX fonts and foreign
languages. Luckily, there's a `mkEnv` function you can use to extend
the default TeX env with any extra packages you need. Here's an example
of editing a LaTeX doc that requires FontAwesome which isn't included
in the default environment. First off, create a `flake.nix` with an
extended TeX env including the `fontawesome` TeX package.

```nix
{
  inputs = {
    nixie.url = "github:c0c0n3/nixie/";
  };
  outputs = { self, nixie }:
  let
    sys = "x86_64-darwin";
  in {
    defaultPackage.${sys} = nixie.pkgs.${sys}.tex.mkEnv [ "fontawesome" ];
  };
}
```

Notice that `x86_64-darwin` up there. It's the Nix label for the system
you build on, 64-bit Intel macOS in my case. You'll have to change it
to match your box. Then you can happily edit away:

```bash
$ nix shell

$ cat > doc.tex
\documentclass{article}
\usepackage{fontawesome}
\begin{document}
  \Huge\faCheckCircle
\end{document}
^D

$ lualatex doc.tex
```

You should get a `doc.pdf` file with a check mark inside a circle.


### Automated PDF generation

Let's try something slightly more exciting. The Nixie TeX environment
exports a `mkPdfs` function you can use to have Nix build your LaTeX
docs for you as PDFs. Start off by creating two LaTeX docs, `hi.tex`
and `today.tex`, with the following content, respectively

```latex
\documentclass{article}
\begin{document}
  \Huge Howzit!
\end{document}
```

```latex
\documentclass{article}
\begin{document}
  \Huge\today
\end{document}
```

then you need a Nix Flake to use the `mkPdfs` function to make Nix
build a PDF for each of the above LaTeX sources. Create a `flake.nix`
file with the content below.

```nix
{
  inputs = {
    nixie.url = "github:c0c0n3/nixie/";
  };

  outputs = { self, nixie }:
  let
    sys = "x86_64-darwin";
  in {
    defaultPackage.${sys} = nixie.pkgs.${sys}.tex.mkPdfs {
      srcDir = ./.;
      targetFiles = [ "hi.tex" "today.tex" ];
    };
  };
}
```

Like I said earlier, that `x86_64-darwin` up there tells Nix what's
the system you're building on. Swap it out with the Nix platform label
for your system. Then ask Nix to build the two PDFs:

```bash
$ nix build
```

You should end up with a `result` symlink pointing to a directory in
the Nix store containing two PDFs: `result/hi.pdf`, with a South African
greeting, and `result/today.pdf` with the current date printed on the
first page. Notice by default `mkPdfs` sets the date LaTeX sees to the
current date, as you can see in `today.pdf`. But there's a knob you
can use to set the date LaTeX should use to something else as we'll
see in the next example—for the details, have a look at `mkPdfs` docs.

One last thing I should mention. You can also ask Nix to drop you into
a shell where you can build the docs yourself. That's basically a shell
with the Nixie TeX env used by `nix build`. For example

```bash
$ nix develop
$ lualatex hi.tex
```

should get you a `hi.pdf` file in the current directory.


### Building PDFs from a remote repo

Nix lets you import a remote repo as a Flake input. So you could use
`mkPdfs` to build PDFs from LaTeX sources in a remote repo. Let's see
how.

In this example, we're going to build the demo slides of the Beamer
Metropolis theme. If you look at the [Metropolis repo][metropolis]
at tag `v1.2`, you'll see a `demo` directory with a `demo.tex` in
there. That's the LaTeX main file from which they build the PDF demo
slides. To build the same slides locally ourselves, we've got to tell
`mkPdfs` to run LaTeX on the `demo.tex` file, taking the `demo` dir
as a source root. Here's a Flake to do that, save it in `flake.nix`.

```nix
{
  description = "Metropolis Beamer theme demo";

  inputs = {
    nixie.url = "github:c0c0n3/nixie/";
    mtheme = {
      flake = false;  # get non-Flake repo into the Nix store
      type = "github";
      owner = "matze";
      repo = "mtheme";
      ref = "v1.2";
      # ^ download tag v1.2; the below commit is more recent and
      # works too if you want to give it a try:
      # rev = "2fa6084b9d34fec9d2d5470eb9a17d0bf712b6c8";
    };
  };

  outputs = { self, nixie, mtheme }:
  let
    sys = "x86_64-darwin";  # replace w/ label for system you're building on
  in {
    defaultPackage.${sys} = nixie.pkgs.${sys}.tex.mkPdfs {
      srcDir = "${mtheme}/demo";
      targetFiles = [ "demo.tex" ];

      # Include fonts required by `demo.tex` that don't ship with
      # Nixie's TeX env.
      extraPkgs = [ "ccicons" "fira" ];

      # Make LaTeX use the timestamp of the last modified file in
      # the repo at v1.2 as current time.
      sourceDateEpoch = "${builtins.toString mtheme.lastModified}";
    };
  };
}
```

Notice how we use the `sourceDateEpoch` param to have `mkPdfs` set
the current time LaTeX sees in the build environment to the timestamp
of the last modified file in the Metropolis repo at tag `v1.2`. In
fact, if you build the Flake with `nix build` and open `result/demo.pdf`
you should be able to see the date on the opening slide is "January
23, 2017". Cool beans.


### Credits

Most of the ideas behind the implementation of `mkPdfs` come from
[this excellent blog post][flyx]. Thanks so much for writing that
up!




[flyx]: https://flyx.org/nix-flakes-latex/
[metropolis]: https://github.com/matze/mtheme
