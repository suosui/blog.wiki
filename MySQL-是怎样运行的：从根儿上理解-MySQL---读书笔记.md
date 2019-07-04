# 字符集和比较规则
* 字符串在计算机里面以**二进制**的形式存储。    
　 mysql需要将字符串**编码**成二级制存进计算机。     
　 mysql需要将二进制**解码**成字符串供用户查询。
* mysql的字符集    
　　1. ASCII字符集      - 收录**128**个字符。    
　　2. ISO 8859-1字符集 - 收录**256**个字符。    
　　3. GB2312字符集     - 收录了**汉字**。    
　　4. utf8字符集       - 收录地球上能想到的所有字符。  
　　.... 等**41**个。   
　　utf8是utf8mb3的别名 1-3字节表示字符  utf8mb4 1-4字节表示字符（存储emoji）。    
   　　　 <table>
　　　        <thead>
　　　            <tr>
　　　                <th>字符集名称</th>
　　　                <th>Maxlen</th>
　　　            </tr>
　　　        </thead>
　　　        <tbody>
　　　            <tr>
　　　                <td>ascii</td>
　　　                <td>1</td>
　　　            </tr>
　　　            <tr>
　　　                <td>latin1</td>
　　　                <td>1</td>
　　　            </tr>
　　　            <tr>
　　　                <td>gb2312</td>
　　　                <td>2</td>
　　　            </tr>
　　　            <tr>
　　　                <td>gbk</td>
　　　                <td>2</td>
　　　            </tr>
　　　            <tr>
　　　                <td>utf8</td>
 　　　               <td>3</td>
　　　            </tr>
　　　            <tr>
 　　　               <td>utf8mb4</td>
　　　                <td>4</td>
　　　            </tr>
 　　　       </tbody>
　　　    </table>
![扫码](https://raw.githubusercontent.com/wiki/suosui/blog/images/juejin/mysql.png)