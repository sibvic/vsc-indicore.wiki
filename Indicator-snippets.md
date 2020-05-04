## createCustomIndicator

Creates custom indicator

Translates into

    local profile = core.indicators:findIndicator(id);
    assert(profile ~= nil, "Please, download and install " .. id .. ".LUA indicator");
    local indicatorParams = profile:parameters();
    indicatorParams:setBoolean("bool", instance.parameters.bool);
    indicatorParams:setInteger("int", instance.parameters.int);
    indicatorParams:setString("str", instance.parameters.str);
    indicatorParams:setDouble("double", instance.parameters.double);
    indi = core.indicators:create(id, source, indicatorParams)