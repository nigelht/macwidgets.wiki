</div>
 </div>
 </div>
 
 <div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <h3><a name="Unified_Tool_Bar_(_)"></a>Unified Tool Bar (<a href="http://exploding-pixels.com/google_code/javadoc/com/explodingpixels/macwidgets/UnifiedToolBar.html" rel="nofollow">Javadoc</a>)<a href="#Unified_Tool_Bar_(_)" class="section_anchor"></a></h3><p>Unified Tool Bars (described <a href="http://developer.apple.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGWindows/chapter_18_section_4.html#//apple_ref/doc/uid/20000961-BABIFCFJ" rel="nofollow">here</a> in the Apple Human Interface Guidelines) provide a container for the most frequently used tools in your application.  This is most likely what your user will want to use for the main navigation. </p><p><img src="http://exploding-pixels.com/google_code/graphics/UnifiedToolBar.png" /> </p><p><strong>Simple Unified Tool Bar example:</strong> </p><pre class="prettyprint">// For some versions of Mac OS X, Java will handle painting the Unified Tool Bar.
// Calling this method ensures that this painting is turned on if necessary.
MacUtils.makeWindowLeopardStyle(frame.getRootPane());

UnifiedToolBar toolBar =  UnifiedToolBar();
JButton button = new JButton(&quot;My Button&quot;);
button.putClientProperty(&quot;JButton.buttonType&quot;, &quot;textured&quot;);

// Create a new mac button based on the JButton.
AbstractButton macButton = MacButtonFactory.makeUnifiedToolBarButton(button);
// Add the button to the left side of the toolbar.
toolBar.addComponentToLeft(button);

// This is so that the window can be dragged from anywhere on the toolbar.
// This is optional, but will make your Java application feel more like an OSX app.
macMainMenu.installWindowDraggerOnWindow(MainFrame);

// Add the toolbar to the frame.
frame.add(toolBar.getComponent(), BorderLayout.NORTH);</pre><h3><a name="iTunes_Table_(_)"></a>iTunes Table (<a href="http://exploding-pixels.com/google_code/javadoc/com/explodingpixels/macwidgets/MacWidgetFactory.html#createITunesTable(javax.swing.table.TableModel)" rel="nofollow">Javadoc</a>)<a href="#iTunes_Table_(_)" class="section_anchor"></a></h3><p>Create an iTunes style table like this: </p><p><img src="http://exploding-pixels.com/google_code/graphics/iTunesTable.png" /> </p><pre class="prettyprint">String[][] data = new String[][]{
        {&quot;A&quot;, &quot;B&quot;, &quot;C&quot;},
        {&quot;D&quot;, &quot;E&quot;, &quot;F&quot;},
        {&quot;G&quot;, &quot;H&quot;, &quot;I&quot;}};
String[] columnNames = String[]{&quot;One&quot;, &quot;Two&quot;, &quot;Three&quot;};
TableModel model = new DefaultTableModel(data, columnNames);
JTable table = MacWidgetFactory.createITunesTable(model);</pre><p>you can add sort indicators by doing this: </p><pre class="prettyprint">TableUtils.SortDelegate sortDelegate = new TableUtils.SortDelegate() {
        public void sort(int columnModelIndex, TableUtils.SortDirection sortDirection) {
            // initiate your sorting here.
        }
    };
TableUtils.makeSortable(table, sortDelegate);</pre><h3><a name="iApp_Scroll_Bars_(_)"></a>iApp Scroll Bars (<a href="http://exploding-pixels.com/google_code/javadoc/com/explodingpixels/macwidgets/IAppWidgetFactory.html" rel="nofollow">Javadoc</a>)<a href="#iApp_Scroll_Bars_(_)" class="section_anchor"></a></h3><p>iApp style scroll bars can be seen in various Apple applications, most notably <a href="http://www.apple.com/itunes" rel="nofollow">iTunes</a>. </p><p><img src="http://exploding-pixels.com/google_code/graphics/iAppScrollBars.png" /> </p><p><strong>Using iApp scroll bars with a JScrollPane</strong> </p><pre class="prettyprint">JScrollPane scrollPane = new JScrollPane(someComponent);
IAppWidgetFactory.makeIAppScrollPane(scrollPane);</pre><p><strong>Using iApp scroll bars with a SourceList<a href="/p/macwidgets/w/edit/SourceList">?</a></strong> </p><pre class="prettyprint">sourceList.useIAppStyleScrollBars();</pre><h3><a name="Heads_Up_Display_(HUD)_(_)"></a>Heads Up Display (HUD) (<a href="http://exploding-pixels.com/google_code/javadoc/com/explodingpixels/macwidgets/HudWindow.html" rel="nofollow">Javadoc</a>)<a href="#Heads_Up_Display_(HUD)_(_)" class="section_anchor"></a></h3><p>HUDs, also know as Transparent Panels, (descibed <a href="http://developer.apple.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGWindows/chapter_18_section_6.html#//apple_ref/doc/uid/20000961-SW24" rel="nofollow">here</a> in the Apple Human Interface Guidelines) provide a way to unobtrusively display transient information. </p><p><img src="http://exploding-pixels.com/google_code/graphics/HeadsUpDisplay.png" /> </p><p><strong>Simple HUD example:</strong> </p><pre class="prettyprint">HudWindow hud = new HudWindow(&quot;Window&quot;);
hud.getJDialog().setSize(300, 350);
hud.getJDialog().setLocationRelativeTo(null);
hud.getJDialog().setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
hud.getJDialog().setVisible(true);</pre><h3><a name="HUD_Style_Controls_(_)"></a>HUD Style Controls (<a href="http://exploding-pixels.com/google_code/javadoc_0.9.4/com/explodingpixels/macwidgets/HudWidgetFactory.html" rel="nofollow">Javadoc</a>)<a href="#HUD_Style_Controls_(_)" class="section_anchor"></a></h3><p>HUD style controls should be used in conjunction with HUD windows. </p><p><img src="http://exploding-pixels.com/google_code/graphics/HUDLabelUI.png" /> </p><pre class="prettyprint">JLabel label = HudWidgetFactory.createHudLabel(&quot;Label&quot;);</pre><p><img src="http://exploding-pixels.com/google_code/graphics/HUDButtonUI.png" /> </p><pre class="prettyprint">JButton button = HudWidgetFactory.createHudButton(&quot;Button&quot;);</pre><p><img src="http://exploding-pixels.com/google_code/graphics/HUDCheckBoxUI.png" /> </p><pre class="prettyprint">JCheckBox checkBox = HudWidgetFactory.createHudCheckBox(&quot;Check Box&quot;);</pre><p><img src="http://exploding-pixels.com/google_code/graphics/HUDCobmoBoxUI.png" /> </p><pre class="prettyprint">JComboBox comboBox = HudWidgetFactory.createHudComboBox(
        new DefaultComboBoxModel(new String[]{&quot;Item One&quot;, &quot;Item Two&quot;, &quot;Item Three&quot;}));</pre><p><img src="http://exploding-pixels.com/google_code/graphics/HUDTextFieldUI.png" /> </p><pre class="prettyprint">JTextField textField = HudWidgetFactory.createHudTextField(&quot;Text field&quot;);</pre><h3><a name="Source_Lists_(_)"></a>Source Lists (<a href="http://exploding-pixels.com/google_code/javadoc/index.html?com/explodingpixels/macwidgets/SourceList.html" rel="nofollow">Javadoc</a>)<a href="#Source_Lists_(_)" class="section_anchor"></a></h3><p>Source Lists (described <a href="http://developer.apple.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGWindows/chapter_18_section_4.html#//apple_ref/doc/uid/20000961-CHDDIGDE" rel="nofollow">here</a> in the Apple Human Interface Guidelines) are a way to navigate or select objects in an application. There are two types of Source Lists: focusable and non-focusable. Focusable Source Lists can receive keyboard focus, and thus be navigated with the arrow keys, whereas non-focusable Source Lists cannot be navigated with the keyboard. Here is a focusable and non-focusable Source List: </p><p><img src="http://exploding-pixels.com/google_code/graphics/iTunesSourceList.png" /> <img src="http://exploding-pixels.com/google_code/graphics/MailSourceListWithControlBar-selection.png" /> </p><p><strong>Simple Source List example:</strong> </p><pre class="prettyprint">SourceListModel model = new SourceListModel();
SourceListCategory category = new SourceListCategory(&quot;Category&quot;);
model.addCategory(category);
model.addItemToCategory(new SourceListItem(&quot;Item&quot;), category);
SourceList sourceList = new SourceList(model);</pre><h3><a name="Dark_Source_Lists_(_)"></a>Dark Source Lists (<a href="http://exploding-pixels.com/google_code/javadoc_0.9.4/com/explodingpixels/macwidgets/SourceListDarkColorScheme.html" rel="nofollow">Javadoc</a>)<a href="#Dark_Source_Lists_(_)" class="section_anchor"></a></h3><p>The <tt>SourceListDarkColorScheme</tt> can be installed on <tt>SourceList</tt>s used in applications where focus on content is critical, like photo editing applications. </p><p><img src="http://exploding-pixels.com/google_code/graphics/iMovieSourceList.png" /> </p><pre class="prettyprint">SourceListModel model = new SourceListModel();
SourceListCategory category = new SourceListCategory(&quot;Category&quot;);
model.addCategory(category);
model.addItemToCategory(new SourceListItem(&quot;Item&quot;), category);
SourceList sourceList = new SourceList(model);
sourceList.setColorScheme(new SourceListDarkColorScheme());</pre><h3><a name="Bottom_Bar_(_)"></a>Bottom Bar (<a href="http://exploding-pixels.com/google_code/javadoc/com/explodingpixels/macwidgets/BottomBar.html" rel="nofollow">Javadoc</a>)<a href="#Bottom_Bar_(_)" class="section_anchor"></a></h3><p>Bottom Bars (described <a href="http://developer.apple.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGWindows/chapter_18_section_4.html#//apple_ref/doc/uid/20000961-SW6" rel="nofollow">here</a> in the Apple Human Interface Guidelines) provide a mechanism to add controls to an application that affect the contents or organization of the window contents. </p><p><img src="http://exploding-pixels.com/google_code/graphics/BottomBar.png" /> </p><p><strong>Simple Bottom Bar example:</strong> </p><pre class="prettyprint">BottomBar bottomBar = BottomBar(BottomBarSize.LARGE);
bottomBar.addComponentToCenter(MacWidgetFactory.createEmphasizedLabel(&quot;My Label&quot;));</pre>
 </div>
 </div>
 </td><tr>
</table>
 </div>