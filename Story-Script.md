# Story Script (XML)

The story script is defined as an `XML` document that records story characters and their scenic interactions. We define two kinds of leaf nodes, namely `<Location />` and `<Character />`, which are under the root node `<Story />`. The `<Location />` node contains five attributes: *Name*, *Id*, *Visible*, *Color*, and *Sessions*. A *Session* refers to a senic group that contains one or more *Characters*. A *Character* contains two attributes: *Name* and *Color*. The `<Span />` nodes represent the *Sessions*, which are characterized by a three-tuple: *Start (Time)*, *End (Time)*, and *Session (Id)*. The sample script （Redhat） is as follows:

```HTML
<?xml version="1.0" encoding="utf-8" ?>
<Story>
  <Locations>
    <Location Name="Red cap's Home" Id="1" Visible="True" Color="LightYellow" Sessions="1, 2" />
    <Location Name="Forest" Id="2" Visible="True" Color="PaleGreen" Sessions="2"></Location>
    <Location Name="Grandmother's Home" Id="3" Visible="True" Color="Pink" Sessions="3"></Location>
  </Locations>
  <Characters>
    <Character Name="Red cap" Color="Red">
      <Span Start="1" End="5" Session="1"></Span>
      <Span Start="5" End="18" Session="2"></Span>
      <Span Start="18" End="22" Session="3"></Span>
    </Character>
    <Character Name="Mother" Color="DarkOrchid">
      <Span Start="1" End="25" Session="1"></Span>
    </Character>
    <Character Name="Grandmother" Color="SaddleBrown">
      <Span Start="10" End="15" Session="3"></Span>
    </Character> 
    <Character Name="Wolf" Color="Black">
      <Span Start="6" End="11" Session="2"></Span>
      <Span Start="11" End="25" Session="3"></Span>
    </Character>
  </Characters>
</Story>

```

## TODO

We plan to provide a simplified `JSON` format to be compatible with the `XML` document. 