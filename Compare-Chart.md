The ButtonKing library is the improved version of the [OneButton](https://github.com/mathertel/OneButton) that use to add more events to a single pushbutton.
It shows how to use an digital input pin with a single pushbutton attached
for detecting some of the typical button press events.
This enables you to reuse the same button for multiple functions and lowers the hardware invests.

These're all events that ButtonKing can detect compare to [OneButton](https://github.com/mathertel/OneButton) library.

| Events | OneButton | ButtonKing |
| --- | --- | --- |
| single click  | :heavy_check_mark: | :heavy_check_mark: |
| double clicks | :heavy_check_mark: | :heavy_check_mark: |
| short-time pressing | :heavy_check_mark: | :heavy_check_mark: |
| long-time pressing | :heavy_multiplication_x: | :heavy_check_mark: |
| long-time releasing | :heavy_check_mark: | :heavy_check_mark: |
| is button pressing | :heavy_check_mark: | :heavy_multiplication_x: |
| duration from press to release | :heavy_check_mark: | :heavy_multiplication_x: |
| short-time pressing after single click | :heavy_multiplication_x: | :heavy_check_mark: |
| long-time pressing after single click | :heavy_multiplication_x: | :heavy_check_mark: |
| long-time releasing after single click | :heavy_multiplication_x: | :heavy_check_mark: |
| triple click | :heavy_multiplication_x: | :heavy_multiplication_x: |

* **is button pressing** can detect **long-time** came before
* **duration from press to release** can calculate by **long-time releasing** minus **short-time pressing**
* **triple click** can detect by **double click** and then **single click**