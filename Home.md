## (Linear) progressive enumeration in 4 Steps
###1: include namespace

`using Progressive.Extensions`

###2: prepare:
`var items = Enumerable.Range(1, 750).AsProgressive();`

###3: subscribe, if you like:
`items.ProgressChanged += (sender, e) => WriteLine(0, $"Progress: {e.Current}%");`

###4: enumerate!
    `foreach (var x in items)
         WriteLine(1, $"Item: {x.Item} / {items.Count}, Progress: {x.Progress}%, Percent: {x.Percent} %");`

the above code will output something like this:
>Progress: 10%
>Item: 77 / 750, Progress: 10%, Percent: 10,2666666666667 %
