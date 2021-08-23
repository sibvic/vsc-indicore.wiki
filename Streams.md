# Streams

## addStreamStyled

Add an output stream with styling to the indicator.

Translates into

    stream_name = instance:addStream("id", |core.Dot,core.Line,core.Bar|, fullName, label, instance.parameters.stream_name_color, firstPeriod, extent);
    stream_name:setWidth(instance.parameters.stream_name_width);
    stream_name:setStyle(instance.parameters.stream_name_style);

## addInternalStream

Add the internal stream.

Translates into

    stream = instance:addInternalStream(firstPeriod, extent);

## createChannel

Create a channel between two streams.

Translates into

    instance:createChannelGroup(label, id, first, second, color, alpha, |true,false|);

## getIndicatorCandle

Gets indicator candle stream.

Translates into

    indi:getCandleOutput(index);

## enumPanes

Enumerates chart panes.

Translates into

    for i = 0, core.host.Window.Panes:getCount() - 1 do
        local pane = core.host.Window.Panes:get(i);
    end

## enumPaneStreams

Enumerates streams on the chart pane.

Translates into

    for ii = 0, pane.Data:getStreamCount() - 1 do
        local stream = pane.Data:getStream(ii);
    end

## getIndiStreamColor

Get indicator stream color

Translates into

    indi.DATA:colorI(period)

## drawLineStream

Fills the stream with a line.

Translates into

    core.drawLine(output, core.rangeTo(to, length), value1, position1, value2, position2, color)

## enumStreams

Enumerate indicator streams.

Translates into

    local streamsCount = indi:getStreamCount();
    for i = 0, streamsCount - 1 do
        local stream = indi:getStream(i);
    end

## getTextOutput

Get indicator's text output

Translates into

    indi:getTextOutput(index)

## getTextOutputCount

Get indicator's text outputs count

Translates into

    indi:getTextOutputCount()

## addTextOutput

Adds a text output stream to the indicator.

Translates into

    id = instance:createTextOutput("id", "name", "font", font_size, core.|H_Center,H_Left,H_Right|, core.|V_Bottom,V_Center,V_Top|, color)

## textOutput_get

The method returns the text label that is set at the specified period.

Translates into

    local level, label, tooltip, color = text_output:get(period)