## toolCreateFunctions

Insert tool creation functions

Translates into

    function CreationStarted()
    end
    function CreationFinished()
    end
    local click = 1;
    function Click(x, y, price, date)
        if click == 1 then
            instance.parameters.start_rate = price;
            instance.parameters.start_date = date;
        end
        click = click + 1;
    end
    function DoubleClick(x, y, price, date)
    end

## toolMovePointFunctions

Insert tool move reference point functions

Translates into

    local movingPointID;
    function MoveReferencePointStart(id)
        movingPointID = id;
    end
    function MoveReferencePoint(x, y, price, date)
        if movingPointID == 1 then
            instance.parameters.date${1:_1} = date;
            instance.parameters.rate${2:_1} = price;
            local referencePoints = core.host.ReferencePoints;
            referencePoints:setReferencePoint(movingPointID,
                instance.parameters.date${1:_1}, instance.parameters.rate${2:_1},
                referencePoints.DATE + referencePoints.PRICE,
                instance.parameters.${2:color}, instance.parameters.${2:width} + 1);
        end
    end
    function MoveReferencePointFinished()
    end