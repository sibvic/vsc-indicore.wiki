# General purpose snippets

## debugTraceClipboard

Translates into

     core.host:trace(tostring(data));

## indicatorInit

Translates into

    function Init()
        indicator:name("Name");
        indicator:description("description");
        indicator:requiredSource(|core.Bar,core.Tick|);
        indicator:type(|core.Oscillator,core.Indicator|);
        -- TODO: parameters
    end