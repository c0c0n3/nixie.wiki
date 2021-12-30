> Little functions to make Flakes slightly sweeter.

Nixie comes with some utils to work with Flakes—see `lib.flakes`.
While the excellent Numtide's [flake-utils][numtide] does most of
what I needed, I wanted to arrange things slightly differently than
they do, especially when it comes to generating a Flake output
set—i.e. the set returned by the `outputs` function attribute defined
in the Flake. So I've rolled out my own little thingie. Read on to
find out how the functions in `lib.flakes` work. For an example of
how to put them to good use, have a look at the Flake in this repo's
root.


### Nix systems

Nix defines [platform labels][nix.platform-labels], like "aarch64-linux",
to identify systems where a package can be built. You can build most
of the Nix packages on these platforms

* aarch64-linux
* aarch64-darwin
* x86_64-linux
* x86_64-darwin

Ideally all the Nixie packages should build on those systems too which
is why `lib.flakes` defines them as the "core" systems. Read up on Nix
[supported platforms][nix.supported-sys] and how well they [support
each system][nix.support-tiers].


### Flake output set

Typically, a Flake output set depends on the systems the Flake targets.
Like I said, Nix identifies systems with labels and expects the Flake
to group output derivations by system as in e.g.

```nix
{
  inputs = {/* inputs spec */};

  outputs = { self, ... }: {
    packages.x86_64-linux = {
      my-app = {/* derivation */};
      my-tool = {/* derivation */};
    };
    packages.aarch64-linux = {
      my-app = {/* derivation */};
      my-tool = {/* derivation */};
    };
  };
}
```

One way to build the Flake output set is to produce a set for each
system the Flake targets and then combine these sets into the final
Flake output set. This is basically what our Flake utils do by encapsulating
the process of producing a system-specific output in a `mkSysOutput`
function that given a system label and the set of Nix packages for
that system outputs a set with the attributes that the system at hand
contributes to the final Flake output set, e.g.

```nix
mkSysOutput = { system, ... }: {
  packages.${system} = {
    my-app = {/* derivation */};
    my-tool = {/* derivation */};
  };
};
```

The difference with Numtide's lib is that the body of the `mkSysOutput`
function defines a partial output set in the exact same way you'd do
that if you were coding it straight into the `outputs` function body
in your Flake.


### Building a Flake output set

`lib.flakes` has some functions you can use to help keep the boilerplate
at bay when putting together a Flake output set. They all piggyback on
a single `buildOutputSet` function that encapsulates the process of
producing a Flake output set from system-specific output sets.

Here's some pseudo (dependent) types to explain what `buildOutputSet`
does.

```haskell
System = "aarch64-linux" | ...   -- all valid Nix system labels
Nixpkgs :: set                   -- Flake's input containing Nix packages
                                 -- for each system (github:NixOs/nixpkgs)
PkgsOf :: System -> set          -- Nix package set for a system
OutGen = { system      :: System;
           mkSysOutput :: System -> PkgsOf System -> set;
        -- param names:   ^ system  ^ sysPkgs
         }

buildOutputSet :: Nixpkgs -> [OutGen] -> set
buildOutputSet nixpkgs [g1, .., gN] =
    (g1.mkSysOutput g1.system (pkgsOf g1.system))
  + ...
  + (gN.mkSysOutput gN.system (pkgsOf gN.system))
```

where `+` merges attribute sets recursively.

A slight variation on the theme of `buildOutputSet` is to build a
Flake output set by combining the outputs produced by a single `mkSysOutput`
function when applied to each input system—think calling `buildOutputSet`
with the same `mkSysOutput` for all the systems. `lib.flakes` has a
`mkOutputSet` function to do just that. Here's a high-level description
 of what `mkOutputSet` does:

```haskell
mkOutputSet :: [System] -> Nixpkgs -> (System -> PkgsOf System -> set)
               -> set
mkOutputSet [s1, .., sN] nixpkgs mkSysOutput =
    (mkSysOutput s1 (pkgsOf s1))
  + ...
  + (mkSysOutput sN (pkgsOf sN))
```

where `+` merges attribute sets recursively.

Notice you'd typically use `mkOutputSet` when you want to output the
same derivations for a whole bunch of systems. If you need to output
different derivations for different systems, you're better off with
`buildOutputSet`. But outputting attributes that don't depend on the
input systems (e.g. a lib function) is okay, since they'll all be the
same for each system output set produced by `mkSysOutput`, so when
`mkOutputSet` merges the individual system outputs into the final
Flake output, you'll end up with those attributes in place as you'd
expect.

If you have a bunch of system labels and `mkSysOutput` functions, you
could call `buildOutputSet` with the output generators (`OutGen`) resulting
from combining the input systems and `mkSysOutput` functions in all
possible ways. That's what `mkOutputSetByCartProd` does and here's a
high-level description of how it works:

```haskell
nixpkgs :: Nixpkgs

systems :: [System]
systems = [s1, .., sM]

mkSysOutputs :: [System -> PkgsOf System -> set]
mkSysOutputs = [f1, .., fN]

mkOutputSetByCartProd systems nixpkgs mkSysOutputs =
    buildOutputSet nixpkgs [
        { system = s1; mkSysOutput = f1; }
        ...
        { system = s1; mkSysOutput = fN; }

        ...

        { system = sM; mkSysOutput = f1; }
        ...
        { system = sM; mkSysOutput = fN; }
    ]
```




[nix.platform-labels]: https://nixos.org/manual/nixpkgs/stable/#var-meta-platforms
[nix.supported-sys]: https://nixos.org/manual/nix/stable/installation/supported-platforms.html
[nix.support-tiers]: https://github.com/NixOS/rfcs/blob/master/rfcs/0046-platform-support-tiers.md
[numtide]: https://github.com/numtide/flake-utils
