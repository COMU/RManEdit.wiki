Man dosyaları aşağıdaki  gibi bölümlerden oluşur.
* NAME
* SYNOPSIS
* DESCRIPTION
* OPTIONS
* BUGS
* AUTHOR
* SEE ALSO
Man dosyası hazırlarken kullanılan etiketler şunlardır:
1. .SH "<text>"
Bölüm başlığıdır. Sola dayalı yazar ve arada boşluk bırakmaz. Eğer yazıda boşluk yoksa tırnaklara gerek yoktur.
2. .SS  "<text>"
Alt başlıktır. 
3. .P 
Paragraf boşluğudur.
4. .IP "<item>"
Paragrafa girintiyle başlar. "item" ifadesinde boşluk yoksa tırnaklara gerek yoktur.
5. .HP
Satırdan sonraki ilk girinti için kullanılır. 
6. .RE
Alanda bir girinti tanımlar.
7. .B
Koyu yazmayı sağlar.
8. .I
İtalik yazmayı sağlar. Bu pek çok terminalde altı çizili olarak gösterilir.
9. .TP
ifadesi sütunlu bir şekilde gösterir. Örneğin <br>
<pre>.TP
0
if OK,
.TP
1
if minor problems (e.g., cannot access subdirectory),
.TP
2
</pre>
Çıktısı şu şekilde olur:


