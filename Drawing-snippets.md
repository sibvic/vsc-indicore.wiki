## enumVisibleBars

Enumerates visible bars in the Draw function.

Translates into

    local from_bar = math.max(source:first(), context:firstBar())
    local to_bar = math.min(context:lastBar(), source:size() - 1)
    for i = from_bar, to_bar, 1 do
        local x_center, x_left, x_right = context:positionOfBar(i);
    end

## context:createPen

Translates into

    context:createPen(objid, |context.SOLID,context.DOT,context.DASH,context.DASHDOT,context.DASHDOTDOT,context:convertPenStyle(penStyle)|, width, color);

## createStyledPen

Translates into

    context:createPen(objid_pen, context:convertPenStyle(instance.parameters.objid_style), instance.parameters.objid_width, instance.parameters.objid_color);