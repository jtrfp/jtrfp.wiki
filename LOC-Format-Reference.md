_This is a work in progress. Content is poorly tested and may change frequently._

LOC files are human-readable ASCII-encoded files, line-terminated with 0D 0A, and consisting of a series of blocks, used for localizing dialog. They are found in Monster Truck Madness 2. The file begins with the lines:
|||
|--|--|
|TRI Message System|String Literal
|num_blocks|(int)|Number of blocks
|LOC|String Literal

 Each block consists of a `@@TAG` line representing a known line of text in the game, optionally followed by a `@COMMENT` line used as notes to the designers, followed by a @@STRING line specifying the new line of text which which to replace it:

|||
|--|--|
|@@TAG|String Literal
|tag_string|(string)
|@@COMMENT|String Literal|Optional
|comment_string|(string)|Optional
|@@STRING|String Literal
|replacement_string|(string)

Strings also have injection tags `<<N>>` where `N` is some unique number, such that a `@@TAG` entry can copy the value which would be in that position then paste it into the `@@STRING` entry. This is useful when inserting player names into messages: Tag: _"Remote Ridicule from <<1>>"_, String: _"That was from <<1>>"_ Sometimes `%s` is used for this purpose. It is not yet clear why.

MTM2 has two LOC files: `UI.POD/UI\MTM2-FUN.LOC` with sillier dialect, and `UI.POD/UI\MTM2-PIG.LOC` with pig latin.