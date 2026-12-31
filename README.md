# fit-zig

<p align="center">
    <em>A decoder and encoder for the FIT file format.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

fit-zig decodes and encodes the activity files of Garmin watches and other fitness devices. The message profile is generated from the FIT SDK, which defines the name, scale and units of each field. A command-line tool converts a file to text, JSON or CSV. The checksum is based on the slicing-by-8 algorithm of [Kounavis and Berry (2005)](https://doi.org/10.1109/ISCC.2005.18).
