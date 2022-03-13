jQuery - Adding a keyboard shortcut. Removing an element on pressing character "R" or "Ctrl +R" on your keyboard.

$(this).on("keydown", function(event){
 if(event.key == "r" && event.ctrlKey){
   $(".members>div:focus").remove();
 }
});

Instead of this option - use delete icon and write functionality to it's click event