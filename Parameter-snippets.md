# Parameter snippets

## priceParam, priceParamClipboard

Add the price parameter.

Translates into

    |indicator,strategy,tool|.parameters:addDouble(id, name, description, defaultValue, minimalValue, maximalValue)
    |indicator,strategy,tool|.parameters:setFlag(id, core.FLAG_PRICE)

## colorParam, colorParamClipboard

Add the color parameter.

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

## transparencyParam

Add indicator/tool parameter for transparency.

Translates into

    |indicator,tool|.parameters:addInteger("transparency", name, description, 50, 0, 100);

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

## averageFunctions

Insert average function. Intended to use with averageParams

Translate into

    function AddAverages(id, name, default)
        strategy.parameters:addString(id, name, "", default);
        strategy.parameters:addStringAlternative(id, "MVA", "", "MVA");
        strategy.parameters:addStringAlternative(id, "EMA", "", "EMA");
        strategy.parameters:addStringAlternative(id, "Wilder", "", "Wilder");
        strategy.parameters:addStringAlternative(id, "LWMA", "", "LWMA");
        strategy.parameters:addStringAlternative(id, "SineWMA", "", "SineWMA");
        strategy.parameters:addStringAlternative(id, "TriMA", "", "TriMA");
        strategy.parameters:addStringAlternative(id, "LSMA", "", "LSMA");
        strategy.parameters:addStringAlternative(id, "SMMA", "", "SMMA");
        strategy.parameters:addStringAlternative(id, "HMA", "", "HMA");
        strategy.parameters:addStringAlternative(id, "ZeroLagEMA", "", "ZeroLagEMA");
        strategy.parameters:addStringAlternative(id, "DEMA", "", "DEMA");
        strategy.parameters:addStringAlternative(id, "T3", "", "T3");
        strategy.parameters:addStringAlternative(id, "ITrend", "", "ITrend");
        strategy.parameters:addStringAlternative(id, "Median", "", "Median");
        strategy.parameters:addStringAlternative(id, "GeoMean", "", "GeoMean");
        strategy.parameters:addStringAlternative(id, "REMA", "", "REMA");
        strategy.parameters:addStringAlternative(id, "ILRS", "", "ILRS");
        strategy.parameters:addStringAlternative(id, "IE/2", "", "IE/2");
        strategy.parameters:addStringAlternative(id, "TriMAgen", "", "TriMAgen");
        strategy.parameters:addStringAlternative(id, "JSmooth", "", "JSmooth");
        strategy.parameters:addStringAlternative(id, "KAMA", "", "KAMA");
        strategy.parameters:addStringAlternative(id, "ARSI", "", "ARSI");
        strategy.parameters:addStringAlternative(id, "VIDYA", "", "VIDYA");
        strategy.parameters:addStringAlternative(id, "HPF", "", "HPF");
        strategy.parameters:addStringAlternative(id, "VAMA", "", "VAMA");
        strategy.parameters:addStringAlternative(id, "Regression", "", "REGRESSION");
    end

    function CreateAverages(period, method, source)
        if method == "MVA" or method == "EMA" or method == "ARSI" 
            or method == "KAMA" or method == "LWMA" or method == "SMMA"
            or method == "VIDYA" or method == "REGRESSION"
        then
            --assert(core.indicators:findIndicator(method) ~= nil, method .. " indicator must be installed");
            return core.indicators:create(method, source, period);
        end
        assert(core.indicators:findIndicator("AVERAGES") ~= nil, "Please, download and install AVERAGES indicator");
        return core.indicators:create("AVERAGES", source, method, period);
    end


## averageParams

Average parameters

Translates into

    |indicator,strategy,tool|.parameters:addInteger("id_period", "name Period", "", period);
    AddAverages("id_method", "name Method", "|MVA,EMA,Wilder,LWMA,SineWMA,TriMA,LSMA,SMMA,HMA,ZeroLagEMA,DEMA,T3,ITrend,Median,GeoMean,REMA,ILRS,IE/2,TriMAgen,JSmooth,KAMA,ARSI,VIDYA,HPF,VAMA|");

## createAverage

Creates averages indicator.

Translates into

    id = CreateAverages(instance.parameters.id_period, instance.parameters.id_method, source);

## pointParams

Parameters for a point

Translates into

    |indicator,tool|.parameters:addDouble("rate_main", "Rate 1", "", 0);
    |indicator,tool|.parameters:addDate("date_main", "Date 1", "", 0);
    |indicator,tool|.parameters:setFlag("date_main", core.FLAG_DATETIME);

## instrumentParam

Instrument parameter.

Translates info

    |indicator,strategy,tool|.parameters:addString("instrument", "name", "", "EUR/USD");
    |indicator,strategy,tool|.parameters:setFlag("instrument", core.FLAG_INSTRUMENTS);

## addStringAlternativeParam, addStringAlternativeParamClipboard

Add string parameters with an alternative.

Translates into

    |indicator,strategy,tool|.parameters:addString("id", "name", "description", "value");
    |indicator,strategy,tool}.parameters:addStringAlternative("id", "name", "description", "value");

## macdParameters

MACD parameters

Translates into

    |indicator,strategy,tool|.parameters:addInteger("macd_SN", "MACD Short EMA", "", 12, 2, 1000);
    |indicator,strategy,tool|.parameters:addInteger("macd_LN", "MACD Long EMA", "", 26, 2, 1000);
    |indicator,strategy,tool|.parameters:addInteger("macd_IN", "MACD Signal", "", 9, 2, 1000);

## getParam

Get a parameter value

Translates into

    instance.parameters:get|Integer,Double|Boolean|String|Date|File|Color|(id)

## tradeParam

Trade parameter.

Translates into

    strategy.parameters:addString("trade", "Trade", "", "");
    strategy.parameters:setFlag("trade", core.FLAG_TRADE);

## atrParameters

ATR parameters

Translates into

    |indicator,strategy,tool|.parameters:addInteger("atr_period", "ATR Period", "", 14);
    |indicator,strategy,tool|.parameters:addDouble("atr_mult", "ATR Multiplicator", "", 1.0);

## bbParameters

BB parameters

Translates into

    |indicator,strategy,tool|.parameters:addInteger("bb_period", "BB Period", "", 14, 2, 1000);
    |indicator,strategy,tool|.parameters:addDouble("bb_deviations", "BB Deviations", "", 2.0, 0.1, 1000);

## sarParameters

SAR parameters

Translates into

    |indicator,strategy,tool|.parameters:addDouble("sar_step", "SAR Step", "", 0.02, 0.001, 1);
    |indicator,strategy,tool|.parameters:addDouble("sar_max", "SAR Max", "", 0.2, 0.001, 10);

## ssdParameters

SSD parameters

Translates into

    |indicator,strategy,tool|.parameters:addInteger("ssd_K", "Number of periods for %K", "The number of periods for %K.", 10, 2, 1000);
    |indicator,strategy,tool|.parameters:addInteger("ssd_SD", "%D slowing periods", "The number of periods for slow %D.", 5, 2, 1000);
    |indicator,strategy,tool|.parameters:addInteger("ssd_D", "Number of periods for %D", "The number of periods for %D.", 5, 2, 1000);

## addIntegerAlternativeParam

Add integer parameters with alternatives

Translates into

    |indicator,strategy,tool|.parameters:addInteger("id", "name", "description", value);
    |indicator,strategy,tool|.parameters:addIntegerAlternative("id", "name", "description", value);

## addPriceTypeParam

Add price parameter

Translates into

    |indicator,strategy,tool|.parameters:addString("id", "name", "description", "|Open,High,Low,Close,Median,Typical,Weighted");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Open", "", "Open");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "High", "", "High");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Low", "", "Low");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Close", "", "Close");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Median", "", "Median");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Typical", "", "Typical");
    |indicator,strategy,tool|.parameters:addStringAlternative("id", "Weighted", "", "Weighted");