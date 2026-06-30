# IP CIDR Reverser

Another quick and dirty self-contained web app that inverts a list of IPv4 CIDRs.

## Usage

Either clone the repo and open `index.html`, or navigate to https://ip-reverse.jfedorova.dev.

Paste one or more IPv4 CIDRs (one per line) into the textarea, and the app will output
the smallest set of CIDRs that covers all of `0.0.0.0/0`, except the ranges you've provided.

Basically, it "carves" your CIDRs out of the whole IPv4 address space.

The result updates in real time as you type or paste.

## Specifics

- bare addresses are coalesced to a /32;
- spaces, commas and blank lines are ignored;
- host bits are masked off automatically;
- overlapping or adjacent ranges are merged;
- and, obviously, only IPv4 is supported (shame on me, of course).

## Example

By entering two CIDRs, such as:

```
20.0.0.0/8
30.0.0.0/16
```

, the tool produces:

```
0.0.0.0/4
16.0.0.0/6
21.0.0.0/8
22.0.0.0/7
24.0.0.0/6
28.0.0.0/7
30.1.0.0/16
30.2.0.0/15
30.4.0.0/14
30.8.0.0/13
30.16.0.0/12
30.32.0.0/11
30.64.0.0/10
30.128.0.0/9
31.0.0.0/8
32.0.0.0/3
64.0.0.0/2
128.0.0.0/1
```

