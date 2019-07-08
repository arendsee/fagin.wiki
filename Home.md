## Troubleshooting

### Incorrect synder offsets

If you get an error like this:

```
record 18486 (some-gene-id:0-385) was truncated\n  file: whatever.fna
```

Then the `synder` offsets are probably wrong.

``` R
# where `con` is your config object
con@synder@offsets
```

If this returns the vector `c(1,x)`, where `x` can be 0 or 1, then the synteny map is probably actually 0-based, not 1-based. So just set the 1 to 0:

``` R
con@synder@offsets[1] <- 0
```

### Incorrect genome length settings

If you get an error like this:

```
record 83 (some-gene-id:1-1000000000) was truncated\n  file: whatever.fna
```

Then the `SeqInfo` object is not being set correctly. `synder` needs to know the
actual length of each genome. The user should not have to do anything special
here, since `fagin` can find the data for you. If you encounter this error, then
something is wrong in `fagin` and you should file an error report.

### Subscript out of bounds

If you get an error like this:
```
ERROR: subscript out of bounds
```
Then the sequence names are not consistent in fna, gff and syn file.
Check your input file, and make the names consistent.

### Negative widths

If you get an error like this:
```
Error in .Call2("solve_user_SEW0", start, end, width, PACKAGE = "IRanges") :
  solving row 20: negative widths are not allowed
```
Then this is a problem with the synteny map. The start position should always be lower than the stop in the target species.

You can fix the file by:
```
awk 'BEGIN{OFS="\t"}{if($5<$6){start=$5;stop=$6}else{start=$6;stop=$5};print $1,$2,$3,$4,start,stop,$7,$8}'  oldfile.syn > newfile.syn
```