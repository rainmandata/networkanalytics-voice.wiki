False Answer Supervision ("FAS") is a type of fraud that occurs when a provider incorrectly bills for more than the actual duration of a call. It falls into 3 main categories.
* Start of billing before actual answer.
* Extra billing after disconnection.
* Billing without actually connecting the call. e.g. fake ring tone or other audio.
<p>
The one we encounter the most is the fake audio wherein your provider connects your call to a media box that is configured to answer all attempts and play some sort of audio in order to bill you for a connected call.<p> 
Most FAS detectors on the market today work by calling specific preprogrammed numbers with known expected result and looking for cases where the returned SIP code or audio does not match the expected result. As an example, if you called a known disconnected number you would naturally expect a 404 to be returned, not something that sounds like a recording of someone pretending to encounter only 1-way audio a la "Hello, hello, I can't hear you. Click."<p> 