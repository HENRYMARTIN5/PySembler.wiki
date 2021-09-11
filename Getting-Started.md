# Getting Started With PySembler
Hi! Thanks for choosing PySembler for your project! Let's go!

Step 1 : Initialize your project. You'll need 4 files / folders. Download the source code of this repo and copy the `/templateData` folder, the `functiondefinitions.py` file and the `pysembler.py` file. Now, create a new file called `config.json` in your project directory. You're now ready to use PySembler!

Step 2 : Write your code. This part is simple, but a lot has changed from standard python. This is what hello world in `asmpy` looks like:

```py
def Main():
    print("Hello, world!", "grey")
```

Notice how `print` has two arguments. The second defines the color. The current available colors are `red`, `green`, `blue` and `grey`.

Step 3 : Configure your project. To configure our Hello World project, open `config.json`. For our project, assuming our Hello World code is called `helloworld.asmpy`, this is what the config should look like:

```json
{
    "Filename" : "helloworld.asmpy",
    "OutputFilename" : "helloworld.asm",
    "DebugEnabled" : "False"
}
```

Step 4 : Compile your python code! To accomplish this, just run `pysembler.py` using the terminal and/or IDE of your choice. The output file will be the file specified in your config. For the sake of this tutorial, the output file is called `helloworld.asm`.

Step 5 : Run your compiled code. Just use NASM to compile your output code, and drop the output into your favorite emulator.

Done!