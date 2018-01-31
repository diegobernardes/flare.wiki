### Defaults
Flare doesn't need a configuration file to run. It has a default value for almost all options available. This values are present at `flare.sample.toml`. The default options can be very useful for debugging and testing on local machines, but is **strongly advised** to not use this settings in a production environment.

### Configuration file
The default behaviour is to look for a file at the same location of the application with the name of `flare.toml`. If it's in another location, is possible to pass a argument, `-c` or `--config`, to tell the location.

### Time values
All time values follows the format defined at [Go language](https://golang.org/pkg/time/#ParseDuration).