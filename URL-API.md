## ChronoViz URL API

ChronoViz supports a `chronoviz://` URL scheme for accepting commands from other applications. These urls should work anywhere you can click on a URL in the system, such as in a text document or email.

### chronoviz://time
All of the parameters are optional. If you omit the `file` parameter, it will control the currently opened document.

<table>
<tr><th>Parameter</th><th>Value</th><th>Description</th></tr>
<tr><td>file</td><td><em>string</em></td><td>Path to a .annotation file</td></tr>
<tr><td>frame</td><td>'+' or '-'</td><td>Move to the next or previous frame</td></tr>
<tr><td>seconds</td><td><em>float</em></td><td>Move the playhead to the timepoint specified as a number of seconds</td></tr>
<tr><td>rate</td><td><em>float</em></td><td>Set the current playback rate</td></tr>
</table>

## Examples

`chronoviz://time?file=/Users/afouse/Data/AttentionMap.annotation&seconds=1475.40