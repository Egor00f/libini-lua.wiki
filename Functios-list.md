this function provide functions from libini
## EnumSections(file, callback(file, sectionName))

## EnumKeys(file, section, callback(filename, section, key, keyValue))

## GetStr(file, section, key, buffLen)

Return string or nil(error)

## SetStr(file, section, key, value buffLen)

## GetInt(file, section, key, defVal)

Return key value or defVal(error)

## SetInt(file, section, key, value)

Return true(ok) or nil(error)

## GetColor(file, section, key, defVal)

Return value(ok) or defVal(error)

## SetColor(file, section, key, value)

Return true(ok) or nil(error)

## GetShortcut(file, section, key)

Return value(error) or nil(error)

## DeleleSection(file, section)

Return 0(ok), -1(file not found), 1 (section not found)
