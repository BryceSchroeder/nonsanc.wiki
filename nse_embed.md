nse_embed is a utility for combining resources/assets (images, sounds, scripts, stylesheets, and text) into a single HTML file. No external files are required; the resource data is encoded in Base64 data URIs.

Usage:
`nse_embed outputfile.html directories/ containing/ resources/`

The resources receive a DOM ID based on their filename. For example, if a resource is in `sprites/mons2.png`, then the ID of the resulting tag will be `<img id="sprites_mons2">`.

Resource types, and the tags they use, are inferred from the file extension (case insensitive):
 * `png`, `gif`, `jpg`: Become (hidden) `<img>` tags.
 * `ogg`, `mp3`, `wav`: Become (hidden) `<audio>` tags.
 * `css`: Becomes a `<style>` tag, which will be disabled with its `onload`.
 * `js`: Becomes a `<script>` tag.
 * `html`, `txt`, `htm`: Becomes a (hidden) `<div>` tag with the contents.