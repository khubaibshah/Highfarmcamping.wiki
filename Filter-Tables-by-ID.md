### This code snippet enables a search for entries with a specific ID in the tables customer overview and booking overview:
keyup means that the function is triggered when I type anything into the input field for search a booking / customer


`$('#booking_id').keyup(function(){
    let id = document.getElementById("booking_id").value;
    let table = document.getElementById("bookingTable");
    let tr = table.getElementsByTagName("tr");
    let i=0;
    let td;
    // Go through all table rows and search for row with desired ID
    for (i = 0; i < tr.length; i++) {
        td = tr[i].getElementsByTagName("td")[0];
        if(td) {
            if(td.innerHTML.indexOf(id)> -1)
            {
                tr[i].style.display = "";
            } else {
                tr[i].style.display = "none";
            }
        }
    }
});`

In dependency of the input rows which contain the input in the column booking/customer ID will be displayed, the other rows will be set invisible