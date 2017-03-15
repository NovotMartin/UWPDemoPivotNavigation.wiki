# Návrh GUI

## Pivot
Do hlavní mřížky `<Grid></Grid>` přidáme `Pivot` a pojmenujeme si ho.

        <Pivot x:Name="rootPivot" >            
            <PivotItem Header="Home"      ManipulationMode="None">  </PivotItem>
            <PivotItem Header="Settings"  ManipulationMode="None" > </PivotItem>          
        </Pivot>
Kvůli problémům na které bychom později narazili (swipe v emulátoru při nastavování RangeSelectoru) přidáme `ManipulationMode="None"`

### Obsah stránky