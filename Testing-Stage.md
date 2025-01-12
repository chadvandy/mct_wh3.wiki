```mermaid
classDiagram
class MCT {
    +register_mod(name) MCT.Mod link "https://github.com/chadvandy/mct_wh3/wiki/API-%E2%80%90-MCT.Mod"
}

class MCT.Mod {
    +set_version(number version_num, string version_name) 
    +get_version() string
}