Fiddling about with Nix dev envs
--------------------------------
> Help wanted!

Lots of times I need an isolated dev env with a bunch of libs and
programs in it. `nix-shell` has been my go-to tool for the job since
with the `mkShell` function you can basically just list the packages
you need and boom, there is your env. But now with Flakes things work
a bit differently it seems. This guy does a great job of [explaining
the differences][ysndr.nix-shells] and then wrapping it all up in a
nice [summary table][ysndr.nix-shells-sum-up].

So what's the proper way of getting a dev env with Nix Flakes? Well,
I'm not entirely sure yet, but here's what I've come up with in the
end, after a bunch of epic fails.


### Combining packages with Flakes

What I'm after is a Flake I can shovel into `nix` to start a shell
where the packages I specify are available and nothing else—think
`nix-shell --pure`. Quit the shell, zap the cruft.

Here's a Flake to create a combined package with `hello` and `cowsay`
for a bunch of systems.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOs/nixpkgs/nixos-21.11";
  };

  outputs = { self, nixpkgs }:
    let
      systems = ["aarch64-linux" "aarch64-darwin" "x86_64-linux"
                 "x86_64-darwin"];

      pkgsOf = system: nixpkgs.legacyPackages.${system};

      mergeSets = nixpkgs.lib.recursiveUpdate;

      mkSysOutput = system:
      let
        sysPkgs = pkgsOf system;
      in {
        packages.${system}.combo = with sysPkgs; buildEnv {
          name = "hello+cowsay";
          paths = [ hello cowsay ];
        };
      };
    in
      with builtins;
      foldl' mergeSets {} (map mkSysOutput systems);
}
```

And here's how you'd use it:

```bash
$ nix shell .#combo
bash-3.2$ hello -g howzit! | cowsay
```
```
 _________
< howzit! >
 --------- 
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

Notice you can accomplish pretty much the same without having to write
a Flake, just list the packages you want on the command line as in

```bash
$ nix shell nixpkgs#hello nixpkgs#cowsay
```

Well, this isn't exactly equivalent to the Flake above though since
if you run it at different times you might get different versions of
`nixpkgs` and so of `hello` and `cowsay`. But you could use a more
accurate [Flake reference][flake.refs] to pin the versions.


### Figuring out Flake shells

After reading [this][reddit.nix-shells] and [that][ysndr.nix-shells]
I reckon I got the general hang of how `nix shell` and `nix develop`
process Flakes but some bits and pieces are still shrouded in mystery.
In fact, I'm still not sure if what I do above to get a shell with
the tools I need in it is actually the "blessed" way of doing that
kind of thing. But hell, it works.

Anyhoo, let's have a look at some of the alternatives I tried. Here's
a Flake outputting a `hi` package as an alias for `hello` and a dev
shell with `hello` and `cowsay` in it.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOs/nixpkgs/nixos-21.11";
  };

  outputs = { self, nixpkgs }:
    let
      systems = ["aarch64-linux" "aarch64-darwin" "x86_64-linux"
                 "x86_64-darwin"];

      pkgsOf = system: nixpkgs.legacyPackages.${system};

      mergeSets = nixpkgs.lib.recursiveUpdate;

      mkSysOutput = system:
      let
        sysPkgs = pkgsOf system;
      in {
        packages.${system}.hi = sysPkgs.hello;

        devShell.${system} = with sysPkgs; mkShell {
          packages = [ hello cowsay ];
        };
      };
    in
      with builtins;
      foldl' mergeSets {} (map mkSysOutput systems);
}
```

Here's what happens when trying to get a shell from the `hi` package.

```bash
$ nix develop .#hi
$ hello
bash: hello: command not found
```

Expected, since `nix develop` is only supposed to include `hi`'s deps
but not the package itself. You basically get dropped into a shell
with all the stuff needed to develop the `hi` Nix package. In fact,
if you run `printenv`, you'll see Nix set up a whole bunch of env vars
so you can easily build the `hi` package and test the various Nix
build phases. Awesome, but not exactly what I need for my own dev
envs where I typically need tools to do stuff that isn't actually related
to Nix package development—e.g. a shell with all the tools I need to
edit and build LaTeX docs. What happens with `nix shell`?

```bash
$ nix shell .#hi

bash-3.2$ hello
Hello, world!

bash-3.2$ printenv
# ... basically Nix set up just the PATH and none of the other vars
# Nix develop adds to the shell environment.
```

Ah, that's better. The package got included and the shell env is sort
of clean. But I typically need more than one program in my own dev
envs, so I need an easy way to combine packages. Could that be `devShell`?
Well, that definitely works as advertised for `nix develop`

```bash
$ nix develop
$ hello -g howzit! | cowsay
# ... cow says howzit! :-)
```

Like I said the shell env contains a whole bunch of vars I actually
won't need if I'm not developing a Nix package. I guess that's not
such a big deal and I could use `nix develop` + `devShell` to whip
together my dev envs. But maybe, `nix shell` will work too? Not a
chance in (s)hell

```bash
$ nix shell
error: flake ... does not provide attribute
'packages.x86_64-darwin.defaultPackage.x86_64-darwin',
'legacyPackages.x86_64-darwin.defaultPackage.x86_64-darwin' or
'defaultPackage.x86_64-darwin'
```

Right. So `nix shell` isn't actually even looking at `devShell`. Just
to confirm that, let's add a default package. Here's what `mkSysOutput`
from earlier looks like with a default package of `hello`.

```nix
      mkSysOutput = system:
      let
        sysPkgs = pkgsOf system;
      in {
        packages.${system}.hi = sysPkgs.hello;
        
        defaultPackage.${system} = sysPkgs.hello;
        
        devShell.${system} = with sysPkgs; mkShell {
          packages = [ hello cowsay ];
        };
      };
```

Running `nix shell` again on the updated Flake shows `hello` got in,
but `cowsay` isn't there. So `nix shell` is actually looking at the
default package and ignoring `devShell`.

```bash
$ nix shell

bash-3.2$ hello
Hello, world!

bash-3.2$ cowsay
bash: cowsay: command not found
```

Would it make any difference if we used a non-default dev shell with
`hello` and `cowsay` in it? Well, here's an updated `mkSysOutput`
with a `hi` dev shell including the two programs.

```nix
      mkSysOutput = system:
      let
        sysPkgs = pkgsOf system;
      in {
        packages.${system}.hi = sysPkgs.hello;
        
        defaultPackage.${system} = sysPkgs.hello;
        
        devShell.${system} = with sysPkgs; mkShell {
          packages = [ hello cowsay ];
        };
        
        devShells.${system}.hi = with sysPkgs; mkShell {
          packages = [ hello cowsay ];
        };
      };
```

And here's what I get

```bash
$ nix shell .#hi
bash-3.2$ hello -g howzit! | cowsay
bash: cowsay: command not found
```

Not surprisingly, `nix shell` is picking up the `hi` package, not the
`hi` dev shell, whereas `nix develop` evaluates the `hi` dev shell

```bash
$ nix develop .#hi
$ hello -g howzit! | cowsay
# cow says howzit! :-)
```


### Bottom line

* `nix shell` starts a clean shell with the package you specify or
  the default package if you don't specify one. It never looks at
  any dev shells you might have defined in your Flake.
* Using [buildEnv][nix.buildEnv] you can whip together a combo package
  `nix shell` can digest.
* At the moment, that's my drop-in replacement for `nix-shell` + `mkShell`
  to build my own dev envs in Flakes land. Is this the proper way of
  doing it? Dunno.
* `nix develop` + package starts a shell with the package deps in it
  but not the package itself. It also sets a bunch of env vars you'll
  need to develop a Nix package.
* `nix develop` + `devShell` starts a shell with all the packages listed
  in the dev shell. It also sets a bunch of env vars you'll need to develop
  a Nix package.
* You could use `nix develop` + `devShell` to create a custom dev env,
  but keep in mind that also sets a bunch of Nix-specific env vars so
  it doesn't look like this method is a clean as the `nix shell` +
  `buildEnv` trick explained at the beginning of this article.




[flake.refs]: https://nixos.org/manual/nix/stable/command-ref/new-cli/nix3-flake.html#flake-references
[nix.buildEnv]: https://nixos.org/manual/nixpkgs/stable/#sec-building-environment
[reddit.nix-shells]: https://www.reddit.com/r/NixOS/comments/r15hx4/nix_shell_vs_nix_develop/
[ysndr.nix-shells]: https://blog.ysndr.de/posts/guides/2021-12-01-nix-shells/
[ysndr.nix-shells-sum-up]: https://blog.ysndr.de/posts/guides/2021-12-01-nix-shells/#summary-table
