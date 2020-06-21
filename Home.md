<h1>Shoutcast Multi Server Statistics v0.2</h1>
Welcome to the Shoutcast Multi Server Statistics wiki!
<h2>Demo</h2>

![Shoutcast Multi Server Statistics v0.1](https://github.com/djphil/shoutstats/blob/master/img/shoutstats-screenshot.jpg?raw=true)

<h2>Features</h2>
* Compatible with Shoutcast V1 and V2<br />

<h2>Requierment</h2>
Php5, Apache

<h2>Download</h2>
<a class="btn btn-default btn-success btn-xs" href="https://github.com/djphil/shoutstats">
<i class="glyphicon glyphicon-save"></i> GitHub</a> Source Code

<h2>Install</h2>
- Edit file inc/config.php (global config)<br>
- Edit file inc/servers.php file (servers config)<br>

<h2>Exemples</h2>
<h3>For Shoutcast V1</h3>
<pre>
$servers = [
    "Radio 1" => [
        "ip" => "127.0.0.1",
        "port" => 8000,
        "sid" => null,
        "type" => "mp3"
    ],
];
</pre>

<h3>For Shoutcast V2</h3>
<pre>
$servers = [
    "Radio 1 (128 Kbs)" => [
        "ip"    => "127.0.0.1",
        "port"  => 8000,
        "sid"   => 1,
        "type"  => "mp3"
    ],

    "Radio 2 (256 Kbs)" => [
        "ip"    => "127.0.0.1",
        "port"  => 8000,
        "sid"   => 2,
        "type"  => "mp3"
    ],

    "Radio 3 (Ogg)" => [
        "ip"    => "127.0.0.1",
        "port"  => 8000,
        "sid"   => 3,
        "type"  => "ogg"
    ],
];
<:pre>

Enjoy!

<h2>License</h2>
GNU/GPL General Public License v3.0

<h2>Credit</h2>
Philippe Lemaire (djphil)