# Pitch Booking Page

The booking page contains a series of checkboxes responsible for filtering the results by pitch type. The HTML5 Standard does not provide native functionality for grouping checkboxes, only for radio buttons. To overcome this, a snippet of [JQuery](https://jquery.com/) is used to ensure that when a user selects an option, it un-selects any others.

![Booking Filter](https://gyazo.com/dff48e112c48947133f2624545913df6)

 `$("input:checkbox").on('click', function () {
        // in the handler, 'this' refers to the box clicked on
        let $box = $(this);
        if ($box.is(":checked")) {
            // the name of the box is retrieved using the .attr() method
            // as it is assumed and expected to be immutable
            let group = "input:checkbox[name='" + $box.attr("name") + "']";
            // the checked state of the group/box on the other hand will change
            // and the current value is retrieved using .prop() method
            $(group).prop("checked", false);
            $box.prop("checked", true);
        } else {
            $box.prop("checked", false);
        }
    });`