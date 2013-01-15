Man dosyaları aşağıdaki  gibi bölümlerden oluşur.
* NAME
* SYNOPSIS
* DESCRIPTION
* OPTIONS
* BUGS
* AUTHOR
* SEE ALSO<br>
Man dosyası hazırlarken kullanılan etiketler şunlardır:<br>
**.SH "text"** <br>
Bölüm başlığıdır. Sola dayalı yazar ve arada boşluk bırakmaz. Eğer yazıda boşluk yoksa tırnaklara gerek yoktur.<br>
**.SS  "text"** <br>
Alt başlıktır. <br>
**.P**<br>
Paragraf boşluğudur.<br>
**.IP "item"**<br>
Paragrafa girintiyle başlar. "item" ifadesinde boşluk yoksa tırnaklara gerek yoktur.<br>
**.HP**<br>
Satırdan sonraki ilk girinti için kullanılır. <br>
**.RE**<br>
Alanda bir girinti tanımlar.<br>
**.B**<br>
Koyu yazmayı sağlar.<br>
**.I**<br>
İtalik yazmayı sağlar. Bu pek çok terminalde altı çizili olarak gösterilir.<br>
**.TP**<br>
ifadesi sütunlu bir şekilde gösterir. Örneğin: <br>
<pre>.TP
0
if OK,
.TP
1
if minor problems (e.g., cannot access subdirectory),
.TP
2
if serious trouble (e.g., cannot access command\-line argument).
</pre>
Çıktısı şu şekilde olur:
<pre>
0      if OK,
1      if minor problems (e.g., cannot access subdirectory),
2      if serious trouble (e.g., cannot access command-line argument).</pre>
**.P**<br>
Yeni paragraf belirtir.<br>
**.br**<br>
Yazının alt satıra geçmesini sağlar.<br>
**.nf**<br>
Nofill (used to suppress normal line filling; used for preformatted text)<br>
**.fi**<br>
Fill (used to resume normal line filling, usually after a .nf)<br>
**./"**<br>
Yorum satırı belirtir.








