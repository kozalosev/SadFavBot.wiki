The `/ocr_stickerpack` command recognizes the text of the stickers of a pack and saves each sticker under that text. The recognition is done by Tesseract, a C++ library the bot calls through cgo with the *gosseract* binding. That's why the code of OCR is compiled only with the `tesseract` build tag. A plain `go build ./...` or `go test ./...` needs no native libraries, but the bot built this way has no such command: it only logs at startup that OCR is disabled.

The simplest way to work with OCR is Docker: the image of the bot is always built with the tag, and Tesseract with its models is inside. If you need the bot outside a container, to attach a debugger for example, Tesseract must be installed on your machine.

In Docker
---------

Nothing but Docker is needed.

* **The whole bot.** `make start` runs the bot with PostgreSQL and Redis (see [[Run and configuration]]). Set `DEBUG=true` in `.env` for long polling instead of the webhook. The logs: `docker logs -f sadfavbot`; stop everything with `make stop`. `make start` rebuilds the image every time, so just run it again after changing the code.
* **The tests of OCR.** `docker build --target ocr-test --progress=plain .` builds a separate stage of the image and runs the tests of the `ocr` package in it with the real Tesseract. The stage is cached, so the tests don't run again on the same code; add `--no-cache-filter ocr-test` to rerun them.
* **A single command without rebuilding the image.** To run one test with `-v`, for example, build the `builder` stage once and run the commands in it with the repository mounted into the container. The stage has no models, so the `.tessdata` directory ([below](#without-docker) is how to fill it) is mounted with the code. The named volume keeps the downloaded Go modules between the runs.

  Bash:
  ```bash
  docker build --target builder -t sadfavbot-builder .
  MSYS_NO_PATHCONV=1 docker run --rm -v "$PWD:/app" -v sadfavbot-gomod:/go/pkg/mod \
    -e GOWORK=off -e CGO_ENABLED=1 -e TESSDATA_PREFIX=/app/.tessdata \
    sadfavbot-builder go test -tags tesseract -run TestExtractMeme -v ./ocr/
  ```
  PowerShell:
  ```powershell
  docker build --target builder -t sadfavbot-builder .
  docker run --rm -v "${PWD}:/app" -v sadfavbot-gomod:/go/pkg/mod `
    -e GOWORK=off -e CGO_ENABLED=1 -e TESSDATA_PREFIX=/app/.tessdata `
    sadfavbot-builder go test -tags tesseract -run TestExtractMeme -v ./ocr/
  ```
  `MSYS_NO_PATHCONV=1` is needed in Git Bash on Windows only: it keeps the shell from rewriting the paths in the arguments. `GOWORK=off` turns `go.work` off: the container doesn't have the sibling checkout of goSadTgBot it refers to, so the version of the framework from `go.mod` is used.

Without Docker
--------------

1. **Install Tesseract** with its headers and a C/C++ compiler:
   * Debian/Ubuntu: `sudo apt install build-essential libtesseract-dev libleptonica-dev`
   * macOS: `brew install tesseract`
   * Windows: install [MSYS2](https://www.msys2.org/), then run in its UCRT64 shell:
     `pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-tesseract-ocr`
2. **Download the models.** The quality of OCR depends a lot on them, so take the ones of the Docker image: *tessdata_fast* 4.1.0. The models of the distributions recognize chat screenshots worse. Put them into the `.tessdata` directory in the root of the repository, which git ignores:
   ```bash
   mkdir -p .tessdata
   for lang in rus eng; do
     curl -fsSL -o .tessdata/$lang.traineddata https://github.com/tesseract-ocr/tessdata_fast/raw/4.1.0/$lang.traineddata
   done
   ```
3. **Set the environment:**

   | Variable          | Linux/macOS             | Windows (MSYS2 UCRT64)                                          |
   |-------------------|-------------------------|-----------------------------------------------------------------|
   | `CGO_ENABLED`     | `1`                     | `1`                                                             |
   | `CC` / `CXX`      | (the system ones)       | `C:/msys64/ucrt64/bin/gcc.exe` / `C:/msys64/ucrt64/bin/g++.exe` |
   | `PATH`            |                         | prepend `C:\msys64\ucrt64\bin` (the DLLs of Tesseract)          |
   | `TESSDATA_PREFIX` | `<repository>/.tessdata` | `<repository>/.tessdata`                                       |

   Build and test with the `tesseract` tag.

### Terminal

Bash (Linux, macOS, or Git Bash on Windows):

```bash
export CGO_ENABLED=1 TESSDATA_PREFIX="$PWD/.tessdata"
# on Windows only:
export CC=C:/msys64/ucrt64/bin/gcc.exe CXX=C:/msys64/ucrt64/bin/g++.exe PATH="/c/msys64/ucrt64/bin:$PATH"

go run -tags tesseract .
go test -tags tesseract ./ocr/
```

PowerShell:

```powershell
$env:CGO_ENABLED = "1"; $env:TESSDATA_PREFIX = "$PWD\.tessdata"
$env:CC = "C:/msys64/ucrt64/bin/gcc.exe"; $env:CXX = "C:/msys64/ucrt64/bin/g++.exe"
$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"

go run -tags tesseract .
go test -tags tesseract ./ocr/
```

### GoLand

1. *Settings | Go | Build Tags*: add `tesseract` to *Custom tags*. The editor then analyzes `ocr/tesseract.go` instead of its stub, and the run configurations with *Use all custom build tags* build the bot with the tag.

   ![The tesseract tag in the settings of GoLand](https://github.com/user-attachments/assets/e049c6c3-d626-446b-9e03-54a2ab85ddf1)
2. Check that the flag is on in the run configuration of the bot (*Go Build*, package `github.com/kozalosev/SadFavBot`) and in the test ones (*Go Test*). Otherwise, put `-tags tesseract` into *Go tool arguments*.
3. Add the variables of step 3 to the environment of those configurations, next to the `.env` file loaded by the *EnvFile* plugin (see [[Run and configuration]]). On Windows, `C:\msys64\ucrt64\bin` is enough for `PATH`. In the screenshot, `TESSDATA_PREFIX` points to the models of the MSYS2 packages (`mingw-w64-ucrt-x86_64-tesseract-data-eng` and `…-rus`). That works too, but for the same results as in Docker, use the `.tessdata` directory.

   ![The run configuration of the bot with OCR](https://github.com/user-attachments/assets/9fc11b51-f2d7-4740-9823-be3d6cf6da98)
4. To have these settings in every new configuration, change the templates of *Go Build* and *Go Test* the same way: *Run | Edit Configurations… | Edit configuration templates…*.

If you don't want to install Tesseract, GoLand can run everything in Docker. The tag of step 1 is still useful for the editor.

* A *Docker Compose* configuration with `docker-compose.yaml` and `docker-compose.override.yaml` and *Build: Always* does the same as `make start`. The logs of the bot are in the *Services* tool window.
* A *Dockerfile* configuration with `Dockerfile` and the build options `--target ocr-test --no-cache-filter ocr-test` runs the tests of OCR on every launch.
* A *Shell Script* configuration with the `docker run` command of [In Docker](#in-docker) runs a single test.
