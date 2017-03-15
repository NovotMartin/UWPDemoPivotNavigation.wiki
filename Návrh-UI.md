# Návrh GUI

## Pivot
Do hlavní mřížky `<Grid></Grid>` přidáme `Pivot` ,pojmenujeme si ho a přidáme položky menu.

        <Pivot x:Name="rootPivot" >            
            <PivotItem Header="Home"      ManipulationMode="None">  </PivotItem>
            <PivotItem Header="Settings"  ManipulationMode="None" > </PivotItem>          
        </Pivot>
Kvůli problémům na které bychom později narazili (swipe v emulátoru při nastavování RangeSelectoru) přidáme `ManipulationMode="None"`
### Obsah stránky
Co bude na bsahem `PivotItem ` píšeme mezi párové tagy. Pro jednoduchost budeme `Controls ` psát přímo do `PivotItem ` a nebudeme pro jednotlivé stránky vytvářet vlastní `Page`

Jako základní kontejner pro `Controls` použijeme `RelativePanel` nebo `StackPanel`
#### Home
Budeme potřebovat:
   * 4x TextBlock na vypsání stavu.
   * 1x Tlačítko na obnovení předpovědi.
   * 1x TextBlock na chybové hlášky a debug zprávy.
                <RelativePanel>
                    <StackPanel>
                        
                        <TextBlock x:Name="TB_misto"   FontSize="15"  Text="Dneska bude ..."/>
                        <TextBlock x:Name="TB_zprava"  FontSize="40"  Text="Ještě nevím" HorizontalAlignment="Center"/>
                        <TextBlock x:Name="TB_stupne"  FontSize="40"  Text=""            HorizontalAlignment="Center"/>
                        <TextBlock x:Name="TB_srazky"  FontSize="20"  Text=""            HorizontalAlignment="Center"/>
                        
                    </StackPanel>

                    <Button x:Name="ButtonRefresh" Content="&#xE72C;" FontFamily="Segoe MDL2 Assets"
                       Click="ButtonRefresh_Click" RelativePanel.Above="TB_Err"
                       RelativePanel.AlignRightWithPanel="True" />

                    <TextBlock x:Name="TB_Err" Text="" RelativePanel.AlignBottomWithPanel="True"
                       Margin="0,0,0,20" Foreground="Red" />
                </RelativePanel>
#### Settings
Použijeme připravený Control z [UWP Community Toolkit ](http://uwpcommunitytoolkit.readthedocs.io/en/master/) pro nastavení komfortní tepelné zóny. Abychom ho mohli použít musíme přidat `namespaceace` do atributů elementu `Page`.

     xmlns:ToolkitControls="using:Microsoft.Toolkit.Uwp.UI.Controls"
Nyní budeme moct přistupovat ke třídám v tomto jmenném prostoru.

Do obsahu stránky vložíme:
* 1x RangeSelector pro výběr rozsahu
* 1x TextBox pro zadání výchozí polohy
* potřebné popisky
