# Parameter snippets

## addLineParams/addLineParamsTool/addLineParamsClipboard/addLineParamsClipboardTool

Add line color, width and style parameters for an indicator or a tool. Clipboard version uses value from the clipboard as an id of the parameters.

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

## strategyIntegerParam, strategyIntegerParamClipboard

Add integer parameter.

Translates into

    strategy.parameters:addInteger(id, name, description, defaultValue, minimalValue, maximalValue)

## indicatorIntegerParam, indicatorIntegerParamClipboard

Add integer parameter.

Translates into

    indicator.parameters:addInteger(id, name, description, defaultValue, minimalValue, maximalValue)