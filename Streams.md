# Streams

## addStreamStyled

Add an output stream with styling to the indicator.

Translates into

    stream_name = instance:addStream("id", |core.Dot,core.Line,core.Bar|, fullName, label, instance.parameters.color, firstPeriod, extent);
    stream_name:setWidth(instance.parameters.width);
    stream_name:setStyle(instance.parameters.style);

## addInternalStream

Add internal stream.

Translates into

    stream = instance:addInternalStream(firstPeriod, extent);

## createChannel

Create channel between two streams.

Translates into

    instance:createChannelGroup(label, id, first, second, color, alpha, |true,false|);