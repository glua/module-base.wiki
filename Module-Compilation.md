```bash
# Download the module you wish to compile's repository
git clone https://github.com/glua/gm_stringtable
cd gm_stringtable

# Ensure any submodules that module depends on have also been cloned
git submodule update --init --recursive

# Compile the module with one of our helper scripts
./build-windows.bat
# OR
./build-linux.sh
```

You'll (by default) find your built module in ./bin.