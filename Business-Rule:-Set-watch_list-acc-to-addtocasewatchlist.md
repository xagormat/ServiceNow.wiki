This business Rule was creating a recursive loop per SN ,  Kloves modified the code 7/31 to the following 

(function executeRule(current, previous /*null when async*/) {

               

                // Add your code here

                //            var watchlist = [];

                //            watchlist = current.watch_list.split(',');

                var str1 = current.watch_list;
                var array = current.watch_list.split(',');

                var gr = new GlideRecord("sys_user");

                gr.addQuery("company",current.account);

                gr.addQuery("u_add_to_case_watchlist",true);

                gr.query();

                while (gr.next()) {

                                var str2 = gr.sys_id.toString();
                                
                                if (array.indexOf(str2) > -1)
                                continue;
                                
                                array.push(str2);

                }
                
                current.watch_list = array.join(',');

})(current, previous);


Old code was 

(function executeRule(current, previous /*null when async*/) {
	
	// Add your code here
	// 	var watchlist = [];
	// 	watchlist = current.watch_list.split(',');
	var str1 = current.watch_list;
	var gr = new GlideRecord("sys_user");
	gr.addQuery("company",current.account);
	gr.addQuery("u_add_to_case_watchlist",true);
	gr.query();
	while (gr.next()) {
		var str2 = gr.sys_id;
		if(!current.watch_list)
			{
			current.watch_list = gr.sys_id;
		}
		else if(str1.indexOf(str2) == -1)
			{
			current.watch_list = current.watch_list +','+ gr.sys_id;	
		}
		current.update();
	}
	
})(current, previous);