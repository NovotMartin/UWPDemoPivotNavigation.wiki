# Návrh GUI

# Pivot
Do hlavní mřížky `<Grid></Grid>` přidáme `Pivot` ,pojmenujeme si ho a přidáme položky menu.

        <Pivot x:Name="rootPivot" >            
            <PivotItem Header="Home"      ManipulationMode="None">  </PivotItem>
            <PivotItem Header="Settings"  ManipulationMode="None" > </PivotItem>          
        </Pivot>
Kvůli problémům na které bychom později narazili (swipe v emulátoru při nastavování RangeSelectoru) přidáme `ManipulationMode="None"`
## Obsah stránky
Co bude na bsahem `PivotItem ` píšeme mezi párové tagy. Pro jednoduchost budeme `Controls ` psát přímo do `PivotItem ` a nebudeme pro jednotlivé stránky vytvářet vlastní `Page`

Jako základní kontejner pro `Controls` použijeme `RelativePanel` nebo `StackPanel`
## Home
Budeme potřebovat:
   * 4x TextBlock na vypsání stavu.
   * 1x TextBlock na chybové hlášky a debug zprávy.
   * (1x Image na ikonku pro předpověď)


                <RelativePanel>
                    <StackPanel>
                        
                        <TextBlock x:Name="TB_misto"   FontSize="15"  Text="Dneska bude ..."/>
                        <TextBlock x:Name="TB_zprava"  FontSize="40"  Text="Ještě nevím" HorizontalAlignment="Center"/>
                        <TextBlock x:Name="TB_stupne"  FontSize="40"  Text=""            HorizontalAlignment="Center"/>
                        <TextBlock x:Name="TB_srazky"  FontSize="20"  Text=""            HorizontalAlignment="Center"/>
                        
                        <Image x:Name="ImageWeatherIcon" Width="200" Height="200" HorizontalAlignment="Center"/>
                    </StackPanel>

                    
                    <TextBlock x:Name="TB_Err" Text="" RelativePanel.AlignBottomWithPanel="True"
                       Margin="0,0,0,20" Foreground="Red" />
                </RelativePanel>
## Settings
Použijeme připravený Control z [UWP Community Toolkit ](http://uwpcommunitytoolkit.readthedocs.io/en/master/) pro nastavení komfortní tepelné zóny. Abychom ho mohli použít musíme přidat `namespaceace` do atributů elementu `Page`.

     xmlns:Toolkit="using:Microsoft.Toolkit.Uwp.UI.Controls"
Nyní budeme moct přistupovat ke třídám v tomto jmenném prostoru. Dále budeme potřebovat zavést **Converter** pro **Double2String**.
Díky němu uvidíme číslo zaokrouhlené na dvě desetinná místa.

Přidáme do projektu třídu a vhodně ji pojmenujeme. Třída musí implementovat `IValueConverter`

    class Double2Temp : IValueConverter
    {
        object IValueConverter.Convert(object value, Type targetType, object parameter, string language)
        {
            var d = (double)value;
            return string.Format("{0} °C", Math.Round(d, 2));
        }
        object IValueConverter.ConvertBack(object value, Type targetType, object parameter, string language)
        {
            throw new NotImplementedException();
        }
    }

Tento Converter ještě budeme muset zavést do zdrojů `MainPage`

    <Page.Resources>
        <local:Double2Temp x:Key="Double2Temp"/>
    </Page.Resources>

Do obsahu stránky vložíme:
* 1x RangeSelector pro výběr rozsahu
* 1x TextBox pro zadání výchozí polohy
* ?x TextBlock pro popisky ovládání

A teď kód...

	 <StackPanel>
		 <TextBlock Text="Nastav teplotni komfort:" />
		 <Toolkit:RangeSelector x:Name="rangeSelector"
		    Minimum="-50" Maximum="50"
		    Width="Auto" Height="40" Margin="50,0,50,0"
		    ValueChanged="RangeSelector_ValueChanged"/>


		<RelativePanel>
			<TextBlock x:Name="txtOd"
			   Text="{Binding RangeMin, Converter={StaticResource Double2Temp}, ElementName=rangeSelector}"
			   RelativePanel.AlignLeftWithPanel="True" Margin="40,0,0,0" TextAlignment="Left"/>
			<TextBlock x:Name="txtDo"
				Text="{Binding RangeMax, Converter={StaticResource Double2Temp}, ElementName=rangeSelector}"
				RelativePanel.AlignRightWithPanel="True" Margin="0,0,40,0" TextAlignment="Right"/>
				
			<TextBlock x:Name="txtVP" Text="Výchozí poloha:" Margin="0,30,0,0" RelativePanel.Below="txtDo"/>
			<TextBox x:Name="TextBoxDefaultPoloha"
				Toolkit:TextBoxRegex.ValidationMode="Forced"
				Toolkit:TextBoxRegex.ValidationType="Number"
				RelativePanel.AlignRightWithPanel="True"
				RelativePanel.AlignVerticalCenterWith="txtVP" Margin="0,50,50,0" Width="Auto"/>
			
		</RelativePanel>                    
	 </StackPanel>

## Command Bar
Abychom mohli elegantně přidat další ovládací prvky, využijeme připraveného Command Baru. Ten umístíme do spodní části stránky do `Page.BottomAppBar`. Přidáme dvě tlačítko. Jedno pro obnovení předpovědi a druhé pro sdílení na Facebook. 

    <Page.BottomAppBar>
        <CommandBar >
            <AppBarButton Icon="Refresh" Label="Refresh" Click="ButtonRefresh_Click"></AppBarButton>
            <AppBarButton Icon="Send" Label="Share" Click="ShareButton_Click"></AppBarButton>
        </CommandBar>
    </Page.BottomAppBar>

## Další užitečné věci
Pomocí následující konstrukce se dá přizpůsobovat UI aktuálním rozměrům 

	<VisualStateManager.VisualStateGroups>
		<VisualStateGroup>
			
			<VisualState>
				<VisualState.StateTriggers>
					<AdaptiveTrigger MinWindowWidth="1000" />
				</VisualState.StateTriggers>
				<VisualState.Setters>
					<Setter Target="SplitViewMenu.DisplayMode" Value="CompactInline" />
					<Setter Target="SplitViewMenu.IsPaneOpen" Value="True" />
				</VisualState.Setters>
			</VisualState>

			<VisualState>
				<VisualState.StateTriggers>
					<AdaptiveTrigger MinWindowWidth="720" />
				</VisualState.StateTriggers>
				<VisualState.Setters>
					<Setter Target="SplitViewMenu.DisplayMode" Value="CompactOverlay" />
					<Setter Target="SplitViewMenu.IsPaneOpen" Value="False" />
				</VisualState.Setters>
			</VisualState>
			
			<VisualState>
				<VisualState.StateTriggers>
					<AdaptiveTrigger MinWindowWidth="0" />
				</VisualState.StateTriggers>
				<VisualState.Setters>
					<Setter Target="SplitViewMenu.DisplayMode" Value="Overlay" />

				</VisualState.Setters>
			</VisualState>
			
		</VisualStateGroup>
	</VisualStateManager.VisualStateGroups>