 Business Rule  "Attachment Only Changes State to Open" was created to move the case from Request Info to Open when and attachment only is sent to the log. 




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



This XML file does not appear to have any style information associated with it. The document tree is shown below.
<xml>
<sys_script>
<abort_action>false</abort_action>
<access>package_private</access>
<action_delete>false</action_delete>
<action_insert>true</action_insert>
<action_query>false</action_query>
<action_update>false</action_update>
<active>true</active>
<add_message>false</add_message>
<advanced>true</advanced>
<change_fields>false</change_fields>
<client_callable>false</client_callable>
<collection>sys_attachment</collection>
<condition>current.table_name == "sn_customerservice_case" </condition>
<description/>
<execute_function>false</execute_function>
<filter_condition table="sys_attachment"/>
<is_rest>false</is_rest>
<message/>
<name>Attachement Update 2</name>
<order>100</order>
<priority>100</priority>
<rest_method/>
<rest_method_text/>
<rest_service/>
<rest_service_text/>
<rest_variables/>
<role_conditions/>
<script>
<![CDATA[
(function executeRule(current, previous /*null when async*/) { var gr = new GlideRecord("sn_customerservice_case"); gr.addQuery("sys_id", current.table_sys_id); //Only do the below functionality if it wasn't last updated by the user gr.addQuery("sys_updated_by", "!=", gs.getUserID()); //Good practice for performance gr.setLimit(1); gr.query(); if (gr.next()) { if (gr.state == "10") { gr.comments= "Attachment uploaded"; } else { gr.state = "10"; } gr.update(); } })(current, previous);
]]>
</script>
<sys_class_name>sys_script</sys_class_name>
<sys_created_by>Mathew.Xagoraris</sys_created_by>
<sys_created_on>2018-06-14 16:33:19</sys_created_on>
<sys_customer_update>false</sys_customer_update>
<sys_domain>global</sys_domain>
<sys_domain_path>/</sys_domain_path>
<sys_id>dc51dc8cdb3e9b003f2df9baae961909</sys_id>
<sys_mod_count>10</sys_mod_count>
<sys_name>Attachement Update 2</sys_name>
<sys_overrides/>
<sys_package display_value="Customer Service" source="sn_customerservice">51d811fad7223100b7490ee60e61034f</sys_package>
<sys_policy/>
<sys_replace_on_upgrade>false</sys_replace_on_upgrade>
<sys_scope display_value="Customer Service">51d811fad7223100b7490ee60e61034f</sys_scope>
<sys_update_name>sys_script_dc51dc8cdb3e9b003f2df9baae961909</sys_update_name>
<sys_updated_by>Mathew.Xagoraris</sys_updated_by>
<sys_updated_on>2018-07-31 18:18:28</sys_updated_on>
<template>123TEXTQUERY321=-- value --^EQ</template>
<when>before</when>
</sys_script>
<sys_translated_text action="delete_multiple" query="documentkey=dc51dc8cdb3e9b003f2df9baae961909"/>
</xml>

