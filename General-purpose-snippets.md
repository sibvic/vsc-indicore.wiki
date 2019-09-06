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

## indicatorPrepare

Translates into

    local source;
    function Prepare(nameOnly)
        source = instance.source;
        local name = string.format("%s(%s)", profile:id(), source:name());
        instance:name(name);
        if nameOnly then
            return ;
        end
    end

## indicatorUpdate

Translates into

    function Update(period, mode)
    end