gem2deb rubygemini debian paketine dönüştüren bir araçtır.<br>
Debian ruby uygulumalarını paketlerken bu aracı tercih etmektedir ([bakınız](http://wiki.debian.org/Teams/Ruby/Packaging#gem2deb_as_the_preferred_packaging_tool_for_ruby_software)).


##gem2deb Kurulumu

testing/unstable sürümlerinde aşağıdaki komut ile yüklenebilir: 

<pre>
# apt-get install gem2deb
</pre>

stable sürümünde ise: 

<pre>
git clone git://github.com/ln/gem2deb.git
cd gem2deb
rake install
</pre>

## Debian Paketi Oluşturma

gem2deb ile debian paketleri iki şekilde oluşturulabiliyor:

<pre>
gem2deb GEMNAME # gem fetch ile gemi indiriyor
gem2deb GEMFILE # yereldeki bir .gem dosyasını kullanıyor.
</pre>

gem2deb verilen gemi metadata.yml dosyasını içeren tar.gz arşivine dönüştürür.<br>
Daha sonra da gem2deb oluşturduğu tar.gz arşivini açarak Debian kaynak paketini hazırlar.<br>
Oluşturulan kaynak paket ikili paketi inşa ederken **dh_ruby** kullanır.

Oluşturduğunuz kaynak paketi [dpkg-buildpackage](http://www.debian.org/doc/manuals/maint-guide/build.en.html#completebuild) komutu ile inşa edebilirsiniz.

<pre>
$ dpkg-buildpackage -us -uc
</pre>

Paketi inşa ettikten sonrada var olan hataları ve Debian politikasına uymayan durumları belirlemek içinde
[lintian](http://lintian.debian.org/) kullanabilirsiniz:

<pre>
$ lintian package_name.deb
</pre>



