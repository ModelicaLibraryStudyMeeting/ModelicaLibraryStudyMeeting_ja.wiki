# Question
extendsして変数に属性を追加するとOpenModelicaでエラーが出て
Duplicate elements (due to inherited elements) not identical:と言われる。
JModelicaでは動く  

within Buildings.Fluid.Sources.BaseClasses;
partial model PartialSource
Modelica.Blocks.Interfaces.RealInput X_in_internal[Medium.nX](
each final unit = "kg/kg")
"Needed to connect to conditional connector";


within Buildings.Fluid.Sources.BaseClasses;
partial model Outside
"Boundary that takes weather data, and optionally trace substances, as an input"
extends Buildings.Fluid.Sources.BaseClasses.PartialSource(final verifyInputs=true);
Modelica.Blocks.Interfaces.RealInput X_in_internal[Medium.nX](
each final unit="kg/kg",
final quantity=Medium.substanceNames)
"Needed to connect to conditional connector";

# Answer
参加メンバーは初めて見る実装方法だが、恐らく実装できるのだろう・・・
Modelica Specificationでサポートされているかは分からない。
ただし、Modelica specificationでサポートされているからといって使用するコンパイラで実装されているかどうかは分からない。