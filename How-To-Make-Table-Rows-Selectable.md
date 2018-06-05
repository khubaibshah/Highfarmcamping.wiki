### This code snippet enables that single rows in customer / booking overview are selectable

By this, customer / booking ID can be catched when selecting a row. By this we can continue with clicking show booking confirmation / edit booking / delete booking or customer...

`            
let rows = document.getElementById('customerTable').getElementsByTagName('tbody')[0].getElementsByTagName('tr');

            for (i = 0; i < rows.length; i++) {
                rows[i].addEventListener('click', function() {
                    if(document.getElementById('customerTable').getElementsByTagName('tbody')[0].getElementsByTagName('tr')[this.rowIndex-1].getElementsByTagName('td')[0].innerHTML !== selectedRowValue){
                        selectedRowValue=document.getElementById('customerTable').getElementsByTagName('tbody')
[0].getElementsByTagName('tr')[this.rowIndex-1].getElementsByTagName('td')[0].innerHTML;

                        let rows2=document.getElementById('customerTable').getElementsByTagName('tbody')[0].getElementsByTagName('tr');

                        for (x = 0; x < rows2.length; x++) {
                            rows2[x].classList.remove('selected');
                        }
                        this.classList.add('selected');
                    }else{

                        this.classList.remove('selected');
                        selectedRowValue = undefined;
                    }

                });
            }`