# MediaMonkey

## Error: Type mismatch: 'CDbI'

Error - Microsoft VEScript runtme error
Type mismatch: 'CDbI'
File: 'C:LlserslTomAndreIAppDataBoamingWediaMonkeyEcriptsD'scogsAutoTagWeb.vbs., Line: 7197, Column: 4

Solution:
File: %userprofile%\AppData\Roaming\MediaMonkey\Scripts\DiscogsAutoTagWeb.vbs
Line: 7197
Replace: ParseValue = CDbl(ms(0))
With: ParseValue = CDbl(Replace(ms(0),".",","))

## Lyrics showing tags

Ok made a workaround myself...

the lyricssearch is done by the java script "lyricsSearch.js" in the scripts folder.
Just add

Code: Select all
   l = l.replace(/<script>.*<\/script>/gi, ''); //Try to work around bug "including scriptcode at start" --- LD

after line 260

Code: Select all
    l = l.replace(/<\/?[^br>]+(>|$)+/gi, ''); // All other HTML tags that isn't <br>


that fixed it for me. But i am still not sure that it will include all lyrics.
(Dont forget to make a backup of the file... just in case 8) )

Regards
--LD

## Auto-Organize Path

    .\OneDrive\Musikk\<Album Artist>\<Album>\$If(<Disc#>,\Disc <Disc#>)\$If(<Track#>, <Track#> - )<Title>
