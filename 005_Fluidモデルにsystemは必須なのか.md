必要じゃないモデルもあれば必要なモデルもある。

<補足 by finback 20190204>
Modelica.Fluid.UsersGuide.BuilingSystemModels.SystemComponent の冒頭に次のような記述があります。

The Modelica.Fluid library is designed so that each model of a system must include an instance system of the System component at the top level, in the same way as the World model of the MultiBody Library. 

ということで、基本的に system コンポーネントを使うことを前提で作られています。

実際問題として、system コンポーネントがなくてもコンパイルが通るかとか正常に動くかいう問題になると、
たとえば Modelica.Fluid.Interfaces.PartialTwoPort は、

outer Modelica Fluid.System system

という行を含んでいて system コンポーネントがないとエラーになります。これを継承したクラスを使うときも同様にエラーになります。
でも、Modelica.Fluid.Interfaces.FluidPort には、この行は無いのでエラーになりません。

したがって、 system に依存しないコネクタやモデルのみを使ってモデルを構成すれはエラーは出ないけど、一個でも依存するものを
含めばエラーになります。



