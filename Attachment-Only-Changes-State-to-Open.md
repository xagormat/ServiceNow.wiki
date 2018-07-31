 


(function executeRule(current, previous /*null when async*/) {

var gr = new GlideRecord("sn_customerservice_case");
gr.addQuery("sys_id", current.table_sys_id);

//Only do the below functionality if it wasn't last updated by the user
gr.addQuery("sys_updated_by", "!=", gs.getUserID());
//Good practice for performance
gr.setLimit(1);
gr.query();

if (gr.next()) {

if (gr.state == "10") {
gr.comments= "Attachment uploaded";
}
else {
gr.state = "10";
}

gr.update();

}

})(current, previous);



