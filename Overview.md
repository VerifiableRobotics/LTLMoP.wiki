LTLMoP is a modular toolkit for high-level, provably-correct robot control.

This page presents an overview of the system, with links to subcomponents for further detail.

<map name="wiki-map_overview" id="wiki-map_overview">
<AREA HREF="contacts.html" SHAPE="RECT" COORDS="0,0,500,500"/>
</map>
<img src="https://ltlmop.github.com/wiki-images/LTLMoP Overview.linked.svg" alt="LTLMoP Overview Diagram" usemap="#wiki-map_overview"/>

In general, workflow within LTLMoP is as follows:

* The user writes a [task specification](Task Specifications) over an [abstraction of the problem](Task Specifications#abstraction) (using [SpecEditor](SpecEditor))
* This specification, combined with a [workspace map](Maps) (created using [RegionEditor](RegionEditor)<sup>1</sup>), is transformed by a [parser](SpecCompiler#parsing) into an [LTL specification](SpecCompiler#ltl-input-format)
* A [synthesis tool](SpecCompiler#synthesis) attempts to create a [discrete control strategy](Strategies) that satisfies the LTL specification.
* If a strategy exists (i.e. the specification is [synthesizable](Analysis#overview)):
  * The [Executor](Executor) composes the discrete strategy with [continuous control handlers](Handler-Subsystem) to create a hybrid controller 
  * The way in which the strategy is composed with handlers is determined by an [execution configuration](ConfigEditor#execution-configurations) (created with [ConfigEditor](ConfigEditor)<sup>1</sup>)
  * This hybrid controller is then used to control a [real or simulated robot](Supported Robots), with real-time execution status displayed in the [Execution Status Monitor](Execution Status Monitor)
* If a strategy does not exist (i.e. the specification is [unsynthesizable](Analysis#overview)):
  * [Analysis tools](Analysis) help the user to determine the cause of unsynthesizability.
  * Some [feedback](Analysis#feedback) is shown directly in SpecEditor, but in more complex cases the interactive [Counter-strategy Visualizer](Mopsy) can provide further insight.

***
<small>1. In most cases, there is no need to manually start any application other than SpecEditor.  They are all accessible from the SpecEditor GUI.</small>