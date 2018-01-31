### Defaults
Flare does not need a configuration file to run. It has a default value for almost all options and they are present at the file `flare.sample.toml`.
If the file is present at the same location of the application with the name of `flare.toml`, it is automatically loaded, if not, it's possible to pass a argument, `-c` or `--config`, to tell the file location.

### Location
The default behaviour is to look for a file named `flare.toml` at the same level of the application. If no file is found, Flare gonna use all the default settings that are listed at [here](https://github.com/diegobernardes/flare/blob/master/services/flare/cmd/flare.sample.toml).

### Time values
All time values follows the format defined at [Go language](https://golang.org/pkg/time/#ParseDuration).