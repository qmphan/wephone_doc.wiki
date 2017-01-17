To implement the function click to call form a back-office, you'll need to follow these steps:

1. Include this javascript in every page that need the function Click2call
<script src="https://admin.wephone.io/public/libs/1.0/wephone_callcenter_1.0.1.js"></script>
2. To make a call using javascript, you need to call this function:
wePhoneCallCenter.make_call(<called number>, <calling number>, <queue_id>, <queue_name>, <custom_data>, <success_cb>, <error_cb>);
Parameters:
<called_number>: The number to be called
<calling_number>: The displayed calling number
<queue_id>: ID of the queue
<queue_name>: Name of the queue (configurable from queue edit page)
<custom_data>: Custom data in JSON format. This data will be attached to the call can can be read using our statistics API.
<success_cb>: The success callback function
<error_cb>: The error callback function

Example:
wePhoneCallCenter.make_call('0122334455', null, null, 'Queue 1', '{"callee_type": "parent"}'); // Make an outgoing call to the number 0122334455 and account it to the "Queue 1".

In order to test this function, you must have connected to wephone's agent panel in the same brower as the CRM. Then try to make a call from the CRM.
When the make_call function is called, wePhone will first call the agent connected on the same browser, only when the agent answers the call will the called number get dialed. 

Code example:
> 
    <script>
        var success_cb = function(data) {
            console.log("Success: ", data);
        };
        var error_cb = function(error_code, error_text) { // error_code: Code d'erreur HTTP. error_text: le message d'erreur
            console.log("Failure: ", error_code, error_text);
        }
        wePhoneCallCenter.make_call("0432323232", "0123438723", null, null, null, success_cb, error_cb);
    </script>
