Question

Buildingライブラリの中でmodel をとりあえず宣言して、protectedの中で実装を行うのはなぜ？

TwoRooms rooCon2 "Model with two rooms";
protected
model TwoRooms "Model with two simple thermal zones, each having three air flow paths"
extends Buildings.Fluid.FMI.ExportContainers.Examples.FMUs.ThermalZones;

Answer

明確なことは分からない。