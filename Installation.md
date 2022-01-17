# Using pre-built binaries

You can use pre-built binaries for this project. You can find them in the releases section of the github. Simply downlaod the correct release for your os :)

Note, you **do not** need golang installed to make these run ^^

# Building from source

Before building this project, you need to have GoLang installed! This project is un-tested on versions earlier than `1.17.X`. 

1. Download this repo (git clone git@github.com:ShadiestGoat/DiscordChatExporter.git, or "Download ZIP")

2. open terminal & cd into the folder with `go.mod`

2. `go get`

3. `go build`

- If you are building for another OS, search, use `GOOS=targetOS` (eg. windows, darwin (which is mac), linux, etc...)

4. The newly created binary should be named `DiscordChatExporter`