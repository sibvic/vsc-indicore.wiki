## debugTraceClipboard

Translates into

     core.host:trace(tostring(data));

## toolInit

Translates into

    function Init()
        tool:name("Tool name");
        tool:description("Tool description");
        tool:icon("");
        tool.creationStrategy:setPattern(core.|Click,DoubleClick,DragClickDragClick|);
        tool.creationStrategy:setMaxClickCount(0);
        tool.creationStrategy:setNeedParamsAfterPattern(|true,false|);
        tool:setTag("group", "Shapes");
        tool:setTag("orderInGroup", "1");
        tool:setTag("NonResetableParameters", "param1,param2");
        tool:setTag("requiredPaneType", "hasStreams");
    end

## strategyInit

Translates into

    function Init()
        strategy:name("Name");
        strategy:description("description");
        strategy:type(|core.Both,core.Signal,core.Strategy|);
        strategy:setTag("NonOptimizableParameters", "StartTime,StopTime,ToTime,signaler_ToTime,signaler_show_alert,signaler_play_soundsignaler_sound_file,signaler_recurrent_sound,signaler_send_email,signaler_email,signaler_show_popup,signaler_debug_alert,use_advanced_alert,advanced_alert_key");
        strategy.parameters:addBoolean("type", "Price Type", "", true);
        strategy.parameters:setFlag("type", core.FLAG_BIDASK);
        strategy.parameters:addString("timeframe", "Timeframe", "", "m1");
        strategy.parameters:setFlag("timeframe", core.FLAG_PERIODS);
        strategy.parameters:addBoolean("AllowTrade", "Allow strategy to trade", "", false);
        strategy.parameters:setFlag("AllowTrade", core.FLAG_ALLOW_TRADE);
        strategy.parameters:addString("Account", "Account to trade on", "", "");
        strategy.parameters:setFlag("Account", core.FLAG_ACCOUNT);
        strategy.parameters:addInteger("Amount", "Trade Amount in Lots", "", 1, 1, 1000000);
        -- TODO: parameters
    end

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

## strategyPrepare

Translates into

    local MAIN_SOURCE_ID = 1
    local main_source;
    function Prepare(nameOnly)
        local name = profile:id() .. "(" .. instance.bid:name() .. ")"
        instance:name(name)
        if nameOnly then
            return
        end

        main_source = ExtSubscribe(MAIN_SOURCE_ID, nil, instance.parameters.timeframe, instance.parameters.type, "bar")
    end

## indicatorUpdate

Translates into

    function Update(period, mode)
    end

## ExtAsyncOperationFinished

Translates into

    function ExtAsyncOperationFinished(cookie, success, message, message1, message2)
    end

## ExtUpdate

Translates into

    function ExtUpdate(id, source, period)
    end

## strategyInclude

Translates into

    dofile(core.app_path() .. "\strategies\standard\include\helper.lua");