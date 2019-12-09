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