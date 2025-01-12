```mermaid
classDiagram
class MCT {
    +register_mod(name) MCT.Mod
}

class MCT.Mod {
    +set_version(number version_num, string version_name) 
    +get_version() string
}