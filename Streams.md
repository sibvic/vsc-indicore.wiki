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