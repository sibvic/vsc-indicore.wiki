# Parameter snippets

## colorParam, colorParamClipboard

Add color parameter.

Translates into

    |indicator,strategy,tool|.parameters:addColor(id, name, description, core.colors().Red);

## addStreamStylingParams/addLineParamsTool/addStreamStylingParamsClipboard/addLineParamsClipboardTool

Add line color, width and style parameters for an indicator or a tool. Clipboard version uses value from the clipboard as an id of the parameters.

Translates into

    indicator.parameters:addColor("id_color", "name Color", "description Color", core.colors().Red);
    indicator.parameters:addInteger("id_width", "name Width", "description Width", 1, 1, 5);
    indicator.parameters:addInteger("id_style", "name Style", "description Style", |core.LINE_SOLID,core.LINE_NONE,core.LINE_DASH,core.LINE_DOT,core.LINE_DASHDOT|);
    indicator.parameters:setFlag("id_style", core.FLAG_LINE_STYLE);

## addLineWidthParam/addLineWidthParamTool/addLineWidthParamClipboard/addLineWidthParamClipboardTool

Add line width parameter for an indicator or a tool. Clipboard version uses value from the clipboard as an id of the parameter.

## addLineStyleParam/addLineStyleParamTool/addLineStyleParamClipboard/addLineStyleParamClipboardTool

Add line style parameter for an indicator or a tool. Clipboard version uses value from the clipboard as an id of the parameter.

## indicatorTransparencyParam

Add indicator parameter for transparency.

Translates into

    indicator.parameters:addInteger(transparency, name, description, 50, 0, 100);

## strategyBidAskParam

Add bid/ask parameter for a strategy

Translates into

    strategy.parameters:addBoolean("type", "Price type", "description", |true,false|);
    strategy.parameters:setFlag("type", core.FLAG_BIDASK);

## integerParam, integerParamClipboard

Add integer parameter.

Translates into

    |indicator,strategy,tool|.parameters:addInteger(id, name, description, defaultValue, minimalValue, maximalValue)

## doubleParam, doubleParamClipboard

Add double parameter.

Translates into

    |indicator,strategy,tool|.parameters:addDouble(id, name, description, defaultValue, minimalValue, maximalValue)

## booleanParam, booleanParamClipboard

Add boolean parameter.

Translates into

    |indicator,strategy,tool|.parameters:addBoolean(id, name, description, defaultValue);

## stringParam, stringParamClipboard

Add string parameter.

Translates into

    |indicator,strategy,tool|.parameters:addString(id, name, description, defaultValue);

## timeframeParam

Timeframe parameter

Translates into

    |indicator,strategy,tool|.parameters:addString("timeframe", "name", "", "m5");
    |indicator,strategy,tool|.parameters:setFlag("timeframe", |core.FLAG_PERIODS,core.FLAG_BARPERIODS|);