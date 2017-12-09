# Using Regex

## Example

	$yourTextualOutput | % { $_ -match '^.*\\(.*)$' | Out-Null; $matches[1] }
