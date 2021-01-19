False Answer Supervision ("FAS") is a type of fraud that occurs when a provider incorrectly bills for more than the actual duration of a call. FAS falls into 3 main categories.
* Start of billing before actual answer.
* Extra billing after disconnection.
* Billing without actually connecting the call. e.g. fake ring tone or other audio.
<p>
The one we encounter the most is the fake audio wherein your provider connects a portion of your calls to a media box that is configured to answer all attempts and play some sort of audio in order to bill you for a connected call.<p> 
Most FAS detectors on the market today work by calling specific preprogrammed numbers with known expected results and looking for cases where the returned SIP code or audio does not match the expected result. As an example, if you called a known disconnected number you would naturally expect a 404 to be returned, not something that sounds like a recording of someone pretending to encounter only 1-way audio a la "Hello, hello, I can't hear you. Click."<p> 
Detecting FAS in this method works perfectly well but requires thousands of sample calls in order to do its job. Our method is somewhat different. We analyze the behavior of your carriers in order to detect patterns that look like FAS. We're not suggesting our method is better. We are suggesting supplementing your existing FAS detection with our method. You've already got your carrier CDR in Rain Man. Might as well make as much use of it as possible.<p>
Prerequisites<br>
* Carrier-side CDR fed into Rain Man.<br>
* Function: fnfas_detection()
<p>
Sample Execution: select * from fnfas_detection('2021-01-01', '2021-01-01 12:00:00');<p>
Executing this function will return a list of carrier trunk groups and IPs that are exhibiting behavior consistent with FAS. It does not mean it for sure is FAS, it means it looks like it. A good way to help confirm any suspicion is to lookup the IPs returned to see what data center they are in. Some little-known data center in some far off land is almost always a FAS box.<p>
If we find something we will even tell you how many minutes were involved and how much you spent on fake audio.
