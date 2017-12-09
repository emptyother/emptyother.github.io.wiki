## Using Regex

    $yourTextualOutput | % { $_ -match '^.*\\(.*)$' | Out-Null; $matches[1] }
