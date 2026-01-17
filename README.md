# Unofficial Apple Icon Composer JSON Schema

[Apple's Icon Composer](https://developer.apple.com/icon-composer/) generates `.icon` folders, containing `icon.json` and an `Assets` folder containing images referenced by the JSON.

I wanted to write a script around `icon.json`, and so I attempted to define a schema for it by reverse engineering.

Here it is: [apple-icon-composer-json-schema.json](apple-icon-composer-json-schema.json)

## How I made it

I downloaded some example icons from Github and generated a schema to validate those. Then, I clicked around in the Icon Composer UI (Xcode 26.2), trying to generate an document that wouldn't validate. I did that for a while until I convinced myself that my schema validates all valid documents.

If you have a valid Icon Composer document that doesn't validate under this schema, file a pull request including your example, and I'll update the schema to match.

Similarly, if this schema validates a document that Icon Composer thinks is invalid, file an issue.