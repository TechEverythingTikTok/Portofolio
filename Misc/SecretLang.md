# SecretLang

A simple message encryptor written in Lua <br>
I will put the source right here because it's small:

```lua
local chars = {
    a = "02", b = "03", c = "04", d = "05", e = "06", f = "07", g = "08", h = "09", i = "10", j = "11", k = "12", l = "13",
    m = "14", n = "15", o = "16", p = "17", q = "18", r = "19", s = "20", t = "21", u = "22", v = "23", w = "24", x = "25",
    y = "26", z = "27",

    ["0"] = "30", ["1"] = "31", ["2"] = "32", ["3"] = "33", ["4"] = "34", ["5"] = "35",
    ["6"] = "36", ["7"] = "37", ["8"] = "38", ["9"] = "39",

    ["="] = "40", ["+"] = "41", ["-"] = "42", ["*"] = "43", ["/"] = "44", [" "] = "99"
}

while true do
    io.write("\nInput string > ")
    local inp = io.read("*line")

    local i = 1
    local build = ""
    while i <= #inp do
        local char = inp:sub(i, i):lower()

        if chars[char] then build = build..chars[char] else build = build..char end
        i = i + 1
    end

    print(build)
end
```