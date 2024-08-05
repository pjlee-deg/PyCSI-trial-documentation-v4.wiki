<!DOCTYPE html>
<html class="writer-html5" lang="en" >
<head>
  <meta charset="utf-8" /><meta name="generator" content="Docutils 0.18.1: http://docutils.sourceforge.net/" />

  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PyCSI 0.1 documentation</title>
      <link rel="stylesheet" href="_static/pygments.css" type="text/css" />
      <link rel="stylesheet" href="_static/css/theme.css" type="text/css" />
  <!--[if lt IE 9]>
    <script src="_static/js/html5shiv.min.js"></script>
  <![endif]-->
  
        <script src="_static/jquery.js?v=5d32c60e"></script>
        <script src="_static/_sphinx_javascript_frameworks_compat.js?v=2cd50e6c"></script>
        <script data-url_root="./" id="documentation_options" src="_static/documentation_options.js"></script>
        <script src="_static/doctools.js"></script>
        <script src="_static/sphinx_highlight.js"></script>
        <script crossorigin="anonymous" integrity="sha256-Ae2Vz/4ePdIu6ZyI/5ZGsYnb+m0JlOmKPjt6XZ9JJkA=" src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.4/require.min.js"></script>
    <script src="_static/js/theme.js"></script>
    <link rel="index" title="Index" href="genindex.html" />
    <link rel="search" title="Search" href="search.html" /> 
</head>

<body class="wy-body-for-nav"> 
  <div class="wy-grid-for-nav">
    <nav data-toggle="wy-nav-shift" class="wy-nav-side">
      <div class="wy-side-scroll">
        <div class="wy-side-nav-search" >

          
          
          <a href="#" class="icon icon-home">
            PyCSI
          </a>
              <div class="version">
                latest
              </div>
        </div><div class="wy-menu wy-menu-vertical" data-spy="affix" role="navigation" aria-label="Navigation menu">
              <p class="caption" role="heading"><span class="caption-text">USER DOCUMENTATION</span></p>
<ul>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-analysis">Analysis</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-file">File</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-tables">Tables</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-groups">Groups</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-exceptions">Exceptions</a></li>
</ul>
<p class="caption" role="heading"><span class="caption-text">TUTORIALS</span></p>
<ul>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/1_Introduction_and_Setup">1. Introduction and Setup</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#Example-model">Example model</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/2_Basic_functions">2. PyCSI Basic Functions</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/3_Table_Operations">3. Table Operations</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/4_Group_Methods">4. Group Methods</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/5_Example_use">5. PyCSI Example Use</a></li>
<li class="toctree-l1"><a class="reference internal" href="index.html#document-notebooks/6_Troubleshooting_and_FAQs">6. Troubleshooting and FAQs</a></li>
</ul>

        </div>
      </div>
    </nav>

    <section data-toggle="wy-nav-shift" class="wy-nav-content-wrap"><nav class="wy-nav-top" aria-label="Mobile navigation menu" >
          <i data-toggle="wy-nav-top" class="fa fa-bars"></i>
          <a href="#">PyCSI</a>
      </nav>

      <div class="wy-nav-content">
        <div class="rst-content">
          <div role="navigation" aria-label="Page navigation">
  <ul class="wy-breadcrumbs">
      <li><a href="#" class="icon icon-home" aria-label="Home"></a></li>
      <li class="breadcrumb-item active">PyCSI 0.1 documentation</li>
      <li class="wy-breadcrumbs-aside">
              <a href="https://github.com/pjlee-deg/PyCSI-trial-documentation-v4/blob/main/docs/source/index" class="fa fa-github"> Edit on GitHub</a>
      </li>
  </ul>
  <hr/>
</div>
          <div role="main" class="document" itemscope="itemscope" itemtype="http://schema.org/Article">
           <div itemprop="articleBody">
             
  <section id="welcome-to-the-pycsi-documentation">
<h1>Welcome to the PyCSI documentation!<a class="headerlink" href="#welcome-to-the-pycsi-documentation" title="Permalink to this heading"></a></h1>
<p><em>© 2015 - 2024 Degenkolb Engineers All Rights Reserved.
Content may not be reproduced, transmitted, distributed, or transferred in any form or by any means without Degenkolb Engineers’ prior written consent.</em></p>
<section id="about-the-project">
<h2>About The Project<a class="headerlink" href="#about-the-project" title="Permalink to this heading"></a></h2>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> is a Python library designed to help users use the CSI
software API. It provides classes that allow the user to connect to and
retrieve data from a CSI software model through single-line functions.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<ol class="arabic simple">
<li><p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> was written for Python 3.10, some functions may not work in
other Python versions.</p></li>
<li><p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> works with the following software:</p>
<ul class="simple">
<li><p>ETABS v18 or higher</p></li>
<li><p>SAP2000 v20 or higher</p></li>
<li><p>SAFE v20 or higher</p></li>
</ul>
</li>
</ol>
</div>
</section>
<section id="download-pycsi">
<h2>Download PyCSI<a class="headerlink" href="#download-pycsi" title="Permalink to this heading"></a></h2>
<p>For instructions on how to download and save this tool locally in your computer, please refer to our <a class="reference external" href="https://degenkolbengineers.sharepoint.com/sites/eng/SitePages/Coders%20Group/[Coders-Group]-GitHub.aspx">Coders Group
guide</a> on GitHub.</p>
</section>
<section id="getting-started">
<h2>Getting Started<a class="headerlink" href="#getting-started" title="Permalink to this heading"></a></h2>
<p>For instructions on how to setup and use PyCSI in your Python script read the Introduction and Setup tutorial file.</p>
</section>
<section id="functions">
<h2>Functions<a class="headerlink" href="#functions" title="Permalink to this heading"></a></h2>
<div class="toctree-wrapper compound">
<span id="document-analysis"></span><section id="analysis">
<h3>Analysis<a class="headerlink" href="#analysis" title="Permalink to this heading"></a></h3>
<p>The <code class="docutils literal notranslate"><span class="pre">Analysis</span></code> component gives access to the model CSI API Analyze Interface
The following are classes and functions available in the <code class="docutils literal notranslate"><span class="pre">Analysis</span></code> component.</p>
<span class="target" id="module-analysis"></span><section id="pycsi-analysis-component">
<h4>PyCSI Analysis component<a class="headerlink" href="#pycsi-analysis-component" title="Permalink to this heading"></a></h4>
<p>The Analysis component gives access to the model CSI API Analyze Interface</p>
</section>
<dl class="py class">
<dt class="sig sig-object py" id="analysis.Analysis">
<em class="property"><span class="pre">class</span><span class="w">  </span></em><span class="sig-prename descclassname"><span class="pre">analysis.</span></span><span class="sig-name descname"><span class="pre">Analysis</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">parent</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#analysis.Analysis" title="Permalink to this definition"></a></dt>
<dd><p>Analysis interface of the Model object.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>parent</strong> (<em>Model</em>) – Instance of a PyCSI Model class.</p>
</dd>
</dl>
<dl class="py method">
<dt class="sig sig-object py" id="analysis.Analysis.delete_results">
<span class="sig-name descname"><span class="pre">delete_results</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">load_cases</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#list" title="(in Python v3.12)"><span class="pre">list</span></a><span class="p"><span class="pre">[</span></span><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a><span class="p"><span class="pre">]</span></span><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#analysis.Analysis.delete_results" title="Permalink to this definition"></a></dt>
<dd><p>Deletes the results for the specified load cases.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>load_cases</strong> – List of load cases which results will be deleted.</p></li>
<li><p><strong>provided</strong> (<em>If not</em>) – </p></li>
<li><p><strong>cases</strong> (<em>results will be deleted for all load</em>) – </p></li>
<li><p><strong>None.</strong> (<em>defined in the model. Defaults to</em>) – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="analysis.Analysis.run_analysis">
<span class="sig-name descname"><span class="pre">run_analysis</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">&#x2192;</span> <span class="sig-return-typehint"><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span></span><a class="headerlink" href="#analysis.Analysis.run_analysis" title="Permalink to this definition"></a></dt>
<dd><p>Runs the analysis for the model object</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="analysis.Analysis.set_load_cases_to_run">
<span class="sig-name descname"><span class="pre">set_load_cases_to_run</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">run</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/functions.html#bool" title="(in Python v3.12)"><span class="pre">bool</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">load_cases</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#list" title="(in Python v3.12)"><span class="pre">list</span></a><span class="p"><span class="pre">[</span></span><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a><span class="p"><span class="pre">]</span></span><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#analysis.Analysis.set_load_cases_to_run" title="Permalink to this definition"></a></dt>
<dd><p>Set the specified load cases to be run.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>run</strong> – If <cite>True</cite>, set the specified load cases to be Run, otherwise set</p></li>
<li><p><strong>Run.</strong> (<em>to Not</em>) – </p></li>
<li><p><strong>load_cases</strong> – List of load cases to be set. If not provided run flag</p></li>
<li><p><strong>to</strong> (<em>will be set for all load cases defined in the model. Defaults</em>) – </p></li>
<li><p><strong>None.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

</dd></dl>

</section>
<span id="document-file"></span><section id="file">
<h3>File<a class="headerlink" href="#file" title="Permalink to this heading"></a></h3>
<p>The <code class="docutils literal notranslate"><span class="pre">File</span></code> component gives access to the model CSI API Analyze Interface
The following are classes and functions available in the <code class="docutils literal notranslate"><span class="pre">File</span></code> component.</p>
<span class="target" id="module-file"></span><section id="pycsi-file-component">
<h4>PyCSI File component<a class="headerlink" href="#pycsi-file-component" title="Permalink to this heading"></a></h4>
<p>The File component gives access to the model CSI API File Interface</p>
</section>
<dl class="py class">
<dt class="sig sig-object py" id="file.File">
<em class="property"><span class="pre">class</span><span class="w">  </span></em><span class="sig-prename descclassname"><span class="pre">file.</span></span><span class="sig-name descname"><span class="pre">File</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">parent</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#file.File" title="Permalink to this definition"></a></dt>
<dd><p>File component class of the model object.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>model_object</strong> (<em>Model</em>) – Instance of a PyCSI Model class.</p>
</dd>
</dl>
<dl class="py method">
<dt class="sig sig-object py" id="file.File.new_model">
<span class="sig-name descname"><span class="pre">new_model</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#file.File.new_model" title="Permalink to this definition"></a></dt>
<dd><p>Initialize a new model on the active api object</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="file.File.open_file">
<span class="sig-name descname"><span class="pre">open_file</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">file</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/pathlib.html#pathlib.Path" title="(in Python v3.12)"><span class="pre">Path</span></a><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em><span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">&#x2192;</span> <span class="sig-return-typehint"><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span></span><a class="headerlink" href="#file.File.open_file" title="Permalink to this definition"></a></dt>
<dd><p>Opens an existing model file.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>file_name</strong> – The path of the model file to be opened.</p>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="file.File.save">
<span class="sig-name descname"><span class="pre">save</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">file_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">path</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/pathlib.html#pathlib.Path" title="(in Python v3.12)"><span class="pre">Path</span></a><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a><span class="w">  </span><span class="p"><span class="pre">|</span></span><span class="w">  </span><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">&#x2192;</span> <span class="sig-return-typehint"><a class="reference external" href="https://docs.python.org/3/library/constants.html#None" title="(in Python v3.12)"><span class="pre">None</span></a></span></span><a class="headerlink" href="#file.File.save" title="Permalink to this definition"></a></dt>
<dd><p>Saves the model with the specified path and file name.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>file_name</strong> – New name to save the model. If not provided, the model</p></li>
<li><p><strong>saved</strong> (<em>is saved using the current name. If the file has not been</em>) – </p></li>
<li><p><strong>raised.</strong> (<em>previously and file_name is omitted an error will be</em>) – </p></li>
<li><p><strong>None.</strong> (<em>to</em>) – </p></li>
<li><p><strong>path</strong> – The full path to where the model will be saved. If not</p></li>
<li><p><strong>provided</strong> – </p></li>
<li><p><strong>Defaults</strong> (<em>the model is saved in the current location.</em>) – </p></li>
<li><p><strong>None.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

</dd></dl>

</section>
<span id="document-tables"></span><section id="tables">
<h3>Tables<a class="headerlink" href="#tables" title="Permalink to this heading"></a></h3>
<p>The <code class="docutils literal notranslate"><span class="pre">Tables</span></code> component gives access to the CSI API Database Tables Interface.
.. automodule:: tables</p>
<blockquote>
<div><dl class="field-list simple">
<dt class="field-odd">members<span class="colon">:</span></dt>
<dd class="field-odd"><p></p></dd>
</dl>
</div></blockquote>
</section>
<span id="document-groups"></span><section id="groups">
<h3>Groups<a class="headerlink" href="#groups" title="Permalink to this heading"></a></h3>
<p>The  <code class="docutils literal notranslate"><span class="pre">Group</span></code> component gives access to the model CSI API Group Interface</p>
<span class="target" id="module-groups"></span><section id="pycsi-groups-component">
<h4>PyCSI Groups component<a class="headerlink" href="#pycsi-groups-component" title="Permalink to this heading"></a></h4>
<p>The Group component gives access to the model CSI API Group Interface</p>
</section>
<dl class="py class">
<dt class="sig sig-object py" id="groups.Groups">
<em class="property"><span class="pre">class</span><span class="w">  </span></em><span class="sig-prename descclassname"><span class="pre">groups.</span></span><span class="sig-name descname"><span class="pre">Groups</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">parent</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups" title="Permalink to this definition"></a></dt>
<dd><p>Group component of the Model Class.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>parent</strong> (<em>Model</em>) – Instance of a PyCSI Model class.</p>
</dd>
</dl>
<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_object_from_label">
<span class="sig-name descname"><span class="pre">add_object_from_label</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">label</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">story</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_object_from_label" title="Permalink to this definition"></a></dt>
<dd><p>Add object to a group specifying its label and story</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>label</strong> – Object’s label.</p></li>
<li><p><strong>story</strong> – Object’s story.</p></li>
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_object_from_name">
<span class="sig-name descname"><span class="pre">add_object_from_name</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">unique_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">object_type</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">replace_group</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/functions.html#bool" title="(in Python v3.12)"><span class="pre">bool</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">remove</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/functions.html#bool" title="(in Python v3.12)"><span class="pre">bool</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_object_from_name" title="Permalink to this definition"></a></dt>
<dd><p>Adds objects to a group specifying its unique name and object type.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>unique_name</strong> – Object unique name in string format.</p></li>
<li><p><strong>object_type</strong> – Object type in string format.</p></li>
<li><p><strong>are</strong> (<em>Accepted values</em>) – </p></li>
<li><p><strong>frame</strong> (<em>-</em>) – </p></li>
<li><p><strong>area</strong> (<em>-</em>) – </p></li>
<li><p><strong>joint</strong> (<em>-</em>) – </p></li>
<li><p><strong>link</strong> (<em>-</em>) – </p></li>
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>replace_group</strong> – If <cite>True</cite>, the specified objects will replace the group.</p></li>
<li><p><strong>False.</strong> (<em>Defaults to</em>) – </p></li>
<li><p><strong>remove</strong> – If <cite>True</cite>, objects will be removed from specified group.</p></li>
<li><p><strong>False.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_from_clipboard_labels">
<span class="sig-name descname"><span class="pre">add_objects_from_clipboard_labels</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_from_clipboard_labels" title="Permalink to this definition"></a></dt>
<dd><p>Add objects to a group specifying its label and story.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>This function requires the user to copy into the clipboard a two-column
dataset containing the following:</p>
<ul class="simple">
<li><p>label: Object label in string format.</p></li>
<li><p>story: Object story in string format.</p></li>
</ul>
</div>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>group_name</strong> – Name of the group to be modified.</p>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_from_clipboard_names">
<span class="sig-name descname"><span class="pre">add_objects_from_clipboard_names</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">wait_for_user</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/functions.html#bool" title="(in Python v3.12)"><span class="pre">bool</span></a></span><span class="w">  </span><span class="o"><span class="pre">=</span></span><span class="w">  </span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_from_clipboard_names" title="Permalink to this definition"></a></dt>
<dd><p>Add objects to a group specifying its unique name and object type.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>This function requires the user to copy into the clipboard a two-column
dataset containing the following:</p>
<ul class="simple">
<li><p>unique_name: Object unique name in string format</p></li>
<li><p>object_type: Object type in string format. See <cite>add_object_from_name()</cite></p></li>
</ul>
<p>for valid object types.</p>
</div>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
<li><p><strong>wait_for_user</strong> – If <cite>True</cite>, the program will pause before executing</p></li>
<li><p><strong>the</strong> (<em>the function to allow the user to copy into the clipboard</em>) – </p></li>
<li><p><strong>False.</strong> (<em>dataset. Defaults to</em>) – </p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_from_dataframe_labels">
<span class="sig-name descname"><span class="pre">add_objects_from_dataframe_labels</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">objects</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><span class="pre">DataFrame</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_from_dataframe_labels" title="Permalink to this definition"></a></dt>
<dd><p>Add objects to a group from a DataFrame specifying its label and story.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>objects</strong> – A two column Dataframe containing the following:</p></li>
<li><p><strong>label</strong> (<em>-</em>) – Object’s label.</p></li>
<li><p><strong>story</strong> (<em>-</em>) – Object’s story.</p></li>
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_from_dataframe_names">
<span class="sig-name descname"><span class="pre">add_objects_from_dataframe_names</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">objects</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><span class="pre">DataFrame</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_from_dataframe_names" title="Permalink to this definition"></a></dt>
<dd><p>Add objects to a group from a DataFrame specifying its unique name
and object type.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>objects</strong> – A two column Dataframe containing the following:</p></li>
<li><p><strong>unique_name</strong> (<em>-</em>) – Object’s unique name.</p></li>
<li><p><strong>object_type</strong> (<em>-</em>) – Object type. See <cite>add_object_from_name()</cite></p></li>
<li><p><strong>types.</strong> (<em>for valid object</em>) – </p></li>
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_of_same_type_from_clipboard_names">
<span class="sig-name descname"><span class="pre">add_objects_of_same_type_from_clipboard_names</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">object_type</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_of_same_type_from_clipboard_names" title="Permalink to this definition"></a></dt>
<dd><p>Add objects of the same type to a group specifying its unique name.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>This function requires the user to copy into the clipboard a single
column dataset containing the object’s unique name in string format.</p>
</div>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
<li><p><strong>object_type</strong> – Object type  in string format. See <cite>add_object_from_name()</cite>
for valid object types.</p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.add_objects_of_same_type_from_dataframe_names">
<span class="sig-name descname"><span class="pre">add_objects_of_same_type_from_dataframe_names</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">unique_names</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><span class="pre">DataFrame</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">object_type</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.add_objects_of_same_type_from_dataframe_names" title="Permalink to this definition"></a></dt>
<dd><p>Add objects of the same type to a group from a DataFrame specifying
its unique name.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>unique_names</strong> – Single column Dataframe containing the object’s unique</p></li>
<li><p><strong>format.</strong> (<em>name in string</em>) – </p></li>
<li><p><strong>group_name</strong> – Name of the group to be modified.</p></li>
<li><p><strong>object_type</strong> – Object type in string format. See <cite>add_object_from_name()</cite></p></li>
<li><p><strong>types.</strong> (<em>for valid object</em>) – </p></li>
</ul>
</dd>
<dt class="field-even">Keyword Arguments<span class="colon">:</span></dt>
<dd class="field-even"><ul class="simple">
<li><p><strong>**kwargs</strong> – See <cite>.add_object_from_name()</cite> for remaining keyword</p></li>
<li><p><strong>arguments.</strong> – </p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.create">
<span class="sig-name descname"><span class="pre">create</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">group_name</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em><span class="sig-paren">)</span><a class="headerlink" href="#groups.Groups.create" title="Permalink to this definition"></a></dt>
<dd><p>Defines a new group definition</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="groups.Groups.get_names">
<span class="sig-name descname"><span class="pre">get_names</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">&#x2192;</span> <span class="sig-return-typehint"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#list" title="(in Python v3.12)"><span class="pre">list</span></a><span class="p"><span class="pre">[</span></span><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a><span class="p"><span class="pre">]</span></span></span></span><a class="headerlink" href="#groups.Groups.get_names" title="Permalink to this definition"></a></dt>
<dd><p>Gets a list of all defined groups in the model</p>
</dd></dl>

</dd></dl>

</section>
<span id="document-exceptions"></span><section id="exceptions">
<h3>Exceptions<a class="headerlink" href="#exceptions" title="Permalink to this heading"></a></h3>
<p>The following <code class="docutils literal notranslate"><span class="pre">exceptions</span></code> are used to indicate errors and warnings raised while
connecting or requesting data to the CSI API.</p>
<span class="target" id="module-exceptions"></span><p>PyCSI custom exceptions classes</p>
<p>The following exceptions are used to indicate errors and warnings raised while
connecting or requesting data to the CSI API</p>
<dl class="py exception">
<dt class="sig sig-object py" id="exceptions.APIBadRequest">
<em class="property"><span class="pre">exception</span><span class="w">  </span></em><span class="sig-prename descclassname"><span class="pre">exceptions.</span></span><span class="sig-name descname"><span class="pre">APIBadRequest</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">message</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em>, <em class="sig-param"><span class="n"><span class="pre">error_code</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/functions.html#int" title="(in Python v3.12)"><span class="pre">int</span></a></span></em><span class="sig-paren">)</span><a class="headerlink" href="#exceptions.APIBadRequest" title="Permalink to this definition"></a></dt>
<dd><p>API Request Error</p>
<p>This exception is raised when the request to the CSI API does not return
any data.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>message</strong> (<em>message -- Error</em>) – </p></li>
<li><p><strong>request</strong> (<em>error_code -- The integer error code from the CSI API</em>) – </p></li>
</ul>
</dd>
<dt class="field-even">Raises<span class="colon">:</span></dt>
<dd class="field-even"><p><strong>Exception APIBadRequest</strong> – </p>
</dd>
</dl>
<p class="rubric">Example</p>
</dd></dl>

<dl class="py exception">
<dt class="sig sig-object py" id="exceptions.APIConnectionError">
<em class="property"><span class="pre">exception</span><span class="w">  </span></em><span class="sig-prename descclassname"><span class="pre">exceptions.</span></span><span class="sig-name descname"><span class="pre">APIConnectionError</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">message</span></span><span class="p"><span class="pre">:</span></span><span class="w">  </span><span class="n"><a class="reference external" href="https://docs.python.org/3/library/stdtypes.html#str" title="(in Python v3.12)"><span class="pre">str</span></a></span></em><span class="sig-paren">)</span><a class="headerlink" href="#exceptions.APIConnectionError" title="Permalink to this definition"></a></dt>
<dd><p>API Connection Error.</p>
<p>This exception is raised when an error occurs while connecting to a model.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters<span class="colon">:</span></dt>
<dd class="field-odd"><p><strong>message</strong> (<em>message -- Error</em>) – </p>
</dd>
<dt class="field-even">Raises<span class="colon">:</span></dt>
<dd class="field-even"><p><strong>Exception APIConnectionError</strong> – </p>
</dd>
</dl>
<p class="rubric">Example</p>
</dd></dl>

</section>
</div>
</section>
<section id="tutorials">
<h2>Tutorials<a class="headerlink" href="#tutorials" title="Permalink to this heading"></a></h2>
<div class="toctree-wrapper compound">
<span id="document-notebooks/1_Introduction_and_Setup"></span><section id="1.-Introduction-and-Setup">
<h3>1. Introduction and Setup<a class="headerlink" href="#1.-Introduction-and-Setup" title="Permalink to this heading"></a></h3>
<div class="line-block">
<div class="line"><em>This is a Jupyter Notebook file, make sure to run all the cells in the presented order to avoid any errors</em></div>
</div>
<section id="PyCSI">
<h4>PyCSI<a class="headerlink" href="#PyCSI" title="Permalink to this heading"></a></h4>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> is a Python library designed to help users connect to the CSI software API. It provides classes that allow the user to connect, modify and retrieve data from a CSI software model through single-line functions.</p>
<section id="Assumptions-and-Limitations">
<h5>Assumptions and Limitations<a class="headerlink" href="#Assumptions-and-Limitations" title="Permalink to this heading"></a></h5>
<ol class="arabic simple">
<li><p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> was written for Python 3.10, some functions may not work in other Python versions.</p></li>
<li><p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> works with the following software:</p>
<ul class="simple">
<li><p>ETABS v18 or higher</p></li>
<li><p>SAP2000 v20 or higher</p></li>
<li><p>SAFE v20 or higher</p></li>
</ul>
</li>
</ol>
</section>
</section>
<section id="Getting-started">
<h4>Getting started<a class="headerlink" href="#Getting-started" title="Permalink to this heading"></a></h4>
<p>PyCSI is a Python library. To use it, one must have an Integrated Developed Environment (IDE), such as Spyder, PyCharm or Visual Studio Code. Familiarity with Python concepts is necessary. Our <a class="reference external" href="https://degenkolbengineers.sharepoint.com/sites/eng/SitePages/Coders%20Group/%5BCoders-Group%5D-Training-Program.aspx">Coders Group Training Program</a> provides introductory Python tutorials, which are highly recommended.</p>
<p>Like other Python tools at Degenkolb, PyCSI is available on GitHub and stored in Degenkolb’s private account. Access the GitHub Repository at <a class="reference external" href="https://github.com/Degenkolb-Internal/PyCSI">https://github.com/Degenkolb-Internal/PyCSI</a>.</p>
<p>To use PyCSI, a personal GitHub account must be registered under <a class="reference external" href="https://github.com/Degenkolb-Internal">Degenkolb-Internal</a>. Please visit the <a class="reference external" href="https://degenkolbengineers.sharepoint.com/sites/eng/SitePages/Coders%20Group/%5BCoders-Group%5D-GitHub.aspx">Coders Group GitHub page</a> for instructions on creating an account and downloading it from a GitHub repository.</p>
<p>Recommendations:</p>
<ul class="simple">
<li><p>PyCSI is a library under constant development. We recommend forking and cloning the repository to keep local copies synced with the latest updates easily.</p></li>
<li><p>Activate the “Watch” feature for the Degenkolb-Internal/PyCSI repository to receive email notifications when updates are available for download.</p></li>
</ul>
</section>
<section id="Initial-Setup">
<h4>Initial Setup<a class="headerlink" href="#Initial-Setup" title="Permalink to this heading"></a></h4>
<section id="Python-version">
<h5>Python version<a class="headerlink" href="#Python-version" title="Permalink to this heading"></a></h5>
<p>All <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> functions have been tested to work with Python 3.10. If you don’t have a Python 3.10 environment installed follow the next instructions:</p>
<ol class="arabic">
<li><p>Anaconda Navigator: Open Anaconda Navigator and launch Anaconda Prompt.</p>
<p><img alt="Open a Anaconda Prompt" class="no-scaled-link" src="notebooks/....imagestutorialsAnaconda_prompt.png" style="width: 900px;" /></p>
</li>
<li><p>Navigate to the <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> folder, for example if <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> is in your desktop</p></li>
</ol>
<div class="highlight-console notranslate"><div class="highlight"><pre><span></span><span class="go">cd C:\Users\USER_NAME\Desktop\PyCSI</span>
</pre></div>
</div>
<ol class="arabic simple" start="3">
<li><p>Finally type the following command:</p></li>
</ol>
<div class="highlight-sh notranslate"><div class="highlight"><pre><span></span>conda<span class="w"> </span>env<span class="w"> </span>create<span class="w"> </span>-f<span class="w"> </span>environment.yml
</pre></div>
</div>
<p>This will create a new environment with Python 3.10 version installed named <code class="docutils literal notranslate"><span class="pre">DEGpy-310</span></code>. Make sure to select your new environment before opening your IDE:</p>
<p><img alt="Select new environment" class="no-scaled-link" src="notebooks/....imagestutorialsnew_environment.png" style="width: 900px;" /></p>
<p>Additionally you will have all the required packages to run PyCSI, so if you did this step you can skip the requirements installation</p>
</section>
<section id="Required-Packages">
<h5>Required Packages<a class="headerlink" href="#Required-Packages" title="Permalink to this heading"></a></h5>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> uses a few third-party packages that need to be installed before you can use it. To aid in the installation of these packages a <a class="reference external" href="..requirements.txt">requirements</a> file is provided. To use this file follow the next instructions:</p>
<ol class="arabic simple">
<li><p>Open the Anaconda Navigator and activate your Python 3.10 environment.</p></li>
<li><p>Launch the Anaconda Prompt and navigate to the <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> main folder. See above for details on this step.</p></li>
<li><p>Finally, type the following command:</p></li>
</ol>
<div class="highlight-console notranslate"><div class="highlight"><pre><span></span><span class="go">pip install -r requirements.txt</span>
</pre></div>
</div>
<p>After this is done, you will be ready to start using <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code></p>
</section>
</section>
<section id="Using-PyCSI">
<h4>Using PyCSI<a class="headerlink" href="#Using-PyCSI" title="Permalink to this heading"></a></h4>
<p>PyCSI is an Object-Oriented Python library. To use it in your python project just do the following:</p>
<ol class="arabic">
<li><p>Copy and paste the pyCSI folder to your project locations. Only the pyCSI folder is needed so it is not necessary to copy the rest of the files or folders (tutorials, test, example_model, etc.). Once you do this, your project folder should look like this:</p>
<p>your_project/ │ ├── pyCSI/ │ ├── <strong>init</strong>.py │ ├── model.py │ └── other_subfolder … │ ├── your_script.py │ └── YOUR_README.md</p>
</li>
<li><p>Inside your_script.py import the pyCSI package</p>
<p>You can import the full package</p>
</li>
</ol>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[1]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Python packages imports</span>
<span class="kn">import</span> <span class="nn">os</span>
<span class="kn">import</span> <span class="nn">sys</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># PyCSI import</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>

<span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
    <span class="c1">###################################################################</span>
    <span class="c1"># The following lines are only necessary for these tutorials</span>
    <span class="kn">from</span> <span class="nn">pathlib</span> <span class="kn">import</span> <span class="n">Path</span>
    <span class="n">pyCSI_dir</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">Path</span><span class="p">(</span><span class="n">os</span><span class="o">.</span><span class="n">getcwd</span><span class="p">())</span><span class="o">.</span><span class="n">parents</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="n">os</span><span class="o">.</span><span class="n">chdir</span><span class="p">(</span><span class="n">pyCSI_dir</span><span class="p">)</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>
    <span class="c1">###################################################################</span>
<br/><br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>

####################################################################
DEGENKOLB ENGINEERS
You are using PyCSI v0.1
Questions or comments contact Luis Pancardo
####################################################################

</pre></div></div>
</div>
<p>…or only import the specific classes needed for your script.</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[2]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">ETABSModel</span>
<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">SAPModel</span>
<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">SAFEModel</span>
<br/></pre></div>
</div>
</div>
<p>The first time you import <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code>, a disclaimer will print in the console. If you see it you are good to go.</p>
</section>
</section>
<section id="Example-model">
<h3>Example model<a class="headerlink" href="#Example-model" title="Permalink to this heading"></a></h3>
<p>The following tutorial files use an example ETABS model located in the <a class="reference external" href="..example_model">example_model folder</a>. You can open the example model before running the tutorial files, or let the script open it automatically.</p>
<p>In the tutorial files you will see the following lines of code:</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[3]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">VERSION</span> <span class="o">=</span> <span class="mi">19</span>
<span class="n">EXAMPLE_LOCATION</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">pyCSI_dir</span><span class="p">,</span> <span class="s1">&#39;docs&#39;</span><span class="p">,</span> <span class="s1">&#39;tutorials&#39;</span><span class="p">,</span> <span class="s1">&#39;resources&#39;</span><span class="p">,</span> <span class="s1">&#39;example_model&#39;</span><span class="p">])</span>
<span class="n">EXAMPLE_NAME</span> <span class="o">=</span> <span class="s1">&#39;pyCSI_example - v&#39;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">VERSION</span><span class="p">)</span> <span class="o">+</span> <span class="s1">&#39;.EDB&#39;</span>
<span class="n">EXAMPLE_FILE</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">EXAMPLE_LOCATION</span><span class="p">,</span> <span class="n">EXAMPLE_NAME</span><span class="p">])</span>
<span class="n">open_file</span> <span class="o">=</span> <span class="kc">False</span>  <span class="c1"># Flag to be used in the next step</span>
<br/></pre></div>
</div>
</div>
<p><strong>Please DO NOT modify these lines</strong>. These are used to open the example model automatically</p>
<section id="Next--&gt;-Basic-Functions">
<h4>Next -&gt; <a class="reference internal" href="index.html#document-notebooks/2_Basic_functions"><span class="doc">Basic Functions</span></a><a class="headerlink" href="#Next-->-Basic-Functions" title="Permalink to this heading"></a></h4>
<p><strong>REMEMBER to shut down the Kernel before leaving</strong></p>
<p>Click <code class="docutils literal notranslate"><span class="pre">Kernel</span> <span class="pre">-&gt;</span> <span class="pre">Shut</span> <span class="pre">Down</span> <span class="pre">Kernel</span></code></p>
<section id="Contact">
<h5>Contact<a class="headerlink" href="#Contact" title="Permalink to this heading"></a></h5>
<p>For questions or comments please reach out to:</p>
<ul class="simple">
<li><p>Luis Pancardo: <a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Daniel Gaspar: <a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>
</section>
<span id="document-notebooks/2_Basic_functions"></span><section id="2.-PyCSI-Basic-Functions">
<h3>2. PyCSI Basic Functions<a class="headerlink" href="#2.-PyCSI-Basic-Functions" title="Permalink to this heading"></a></h3>
<div class="line-block">
<div class="line"><em>This is a Jupyter Notebook file, make sure to run all the cells in the presented order to avoid any errors</em></div>
</div>
<p>This tutorial details the basic classes and methods of <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code>. This example uses an ETABS model; however, connecting to a SAP2000 or SAFE model is done by changing only the ETABSmodel class for the desired software.</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[11]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Python packages imports</span>
<span class="kn">import</span> <span class="nn">os</span>
<span class="kn">import</span> <span class="nn">sys</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># PyCSI import</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>

<span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
    <span class="c1">###################################################################</span>
    <span class="c1"># The following lines are only necessary for these tutorials</span>
    <span class="kn">from</span> <span class="nn">pathlib</span> <span class="kn">import</span> <span class="n">Path</span>
    <span class="n">pyCSI_dir</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">Path</span><span class="p">(</span><span class="n">os</span><span class="o">.</span><span class="n">getcwd</span><span class="p">())</span><span class="o">.</span><span class="n">parents</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="n">os</span><span class="o">.</span><span class="n">chdir</span><span class="p">(</span><span class="n">pyCSI_dir</span><span class="p">)</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>
    <span class="c1">###################################################################</span>
</pre></div>
</div>
</div>
<section id="Connecting-to-an-ETABS-model">
<h4>Connecting to an ETABS model<a class="headerlink" href="#Connecting-to-an-ETABS-model" title="Permalink to this heading"></a></h4>
<section id="Instantiate-model-class">
<h5>Instantiate model class<a class="headerlink" href="#Instantiate-model-class" title="Permalink to this heading"></a></h5>
<div class="line-block">
<div class="line">To start the connection process, you must create an instance of the ETABSmodel class.</div>
<div class="line">Instantiating with no arguments will connect to the ETABS version in the registry.</div>
</div>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[12]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">default_model</span> <span class="o">=</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">ETABSModel</span><span class="p">()</span>
<br/></pre></div>
</div>
</div>
<p>You can also provide the version argument to connect to an specific version of the software</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[13]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">VERSION</span> <span class="o">=</span> <span class="mi">21</span>
<span class="n">version_specific_model</span> <span class="o">=</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">ETABSModel</span><span class="p">(</span><span class="n">version</span><span class="o">=</span><span class="n">VERSION</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<p>This example will use the v21 model</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[14]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span> <span class="o">=</span> <span class="n">version_specific_model</span>
<br/></pre></div>
</div>
</div>
</section>
<section id="Connect-to-a-model">
<h5>Connect to a model<a class="headerlink" href="#Connect-to-a-model" title="Permalink to this heading"></a></h5>
<p>The ETABSModel class has provides different forms to connect to an ETABS model.</p>
<section id="Connecting-to-an-active-model">
<h6>Connecting to an active model<a class="headerlink" href="#Connecting-to-an-active-model" title="Permalink to this heading"></a></h6>
<p>The <code class="docutils literal notranslate"><span class="pre">.get_model()</span></code> method will try to connect to an active model. If no active model is found, an <code class="docutils literal notranslate"><span class="pre">APIConnectionError</span></code> is raised.</p>
<p>The following code tries to connect to an active model, if there is no active model the <code class="docutils literal notranslate"><span class="pre">APIConnectionError</span></code> is caught and the open_file flag is set to <code class="docutils literal notranslate"><span class="pre">True</span></code>.</p>
<p>If the connection is successful, it checks that the name of the model matches the example model. If it does not match, then the open_file flag is also set to <code class="docutils literal notranslate"><span class="pre">True</span></code>.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[15]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># example_model location</span>
<span class="c1"># DO NOT MODIFY THE FOLLOWING LINES</span>
<span class="n">EXAMPLE_LOCATION</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">pyCSI_dir</span><span class="p">,</span> <span class="s1">&#39;docs&#39;</span><span class="p">,</span> <span class="s1">&#39;tutorials&#39;</span><span class="p">,</span> <span class="s1">&#39;resources&#39;</span><span class="p">,</span> <span class="s1">&#39;example_model&#39;</span><span class="p">])</span>
<span class="n">EXAMPLE_NAME</span> <span class="o">=</span> <span class="s1">&#39;pyCSI_example - v&#39;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">VERSION</span><span class="p">)</span> <span class="o">+</span> <span class="s1">&#39;.EDB&#39;</span>
<span class="n">EXAMPLE_FILE</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">EXAMPLE_LOCATION</span><span class="p">,</span> <span class="n">EXAMPLE_NAME</span><span class="p">])</span>
<span class="n">open_file</span> <span class="o">=</span> <span class="kc">False</span>  <span class="c1"># Flag to be used in the next step</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># Calling get_model() with no arguments connects to an active model</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">()</span>
    <span class="n">file_name</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span>  <span class="c1"># Get the name of the connected model</span>

    <span class="c1"># Check that the connected model is the pyCSI_example - v21.EDB file</span>
    <span class="c1"># If not, set the flag to open the model in the next step</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="n">file_name</span> <span class="o">==</span> <span class="n">EXAMPLE_NAME</span><span class="p">:</span>
        <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Not connected to Example Model&#39;</span><span class="p">)</span>
        <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>



<span class="k">except</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">APIConnectionError</span><span class="p">:</span>
    <span class="c1"># If no active model is found, an Attribute error is raised</span>
    <span class="c1"># Set the flag to open the model in the next step</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;No active model found&#39;</span><span class="p">)</span>
    <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Successfully connected to pyCSI_example - v21.EDB
</pre></div></div>
</div>
</section>
<section id="Create-a-new-window-and-open-an-existing-model">
<h6>Create a new window and open an existing model<a class="headerlink" href="#Create-a-new-window-and-open-an-existing-model" title="Permalink to this heading"></a></h6>
<p>If you want to create a new window of the program, use the <code class="docutils literal notranslate"><span class="pre">.get_model(active_model[,</span> <span class="pre">file_location])</span></code> method and specify the argument <code class="docutils literal notranslate"><span class="pre">active_model</span> <span class="pre">=</span> <span class="pre">False</span></code>. You can also provide a file location to open an existing model.</p>
<p>The following code will create a new window and open the example model, only if the open_file flag was set to <code class="docutils literal notranslate"><span class="pre">True</span></code> in the last step</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[16]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="k">if</span> <span class="n">open_file</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Opening example model&#39;</span><span class="p">)</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">(</span><span class="n">active_model</span><span class="o">=</span><span class="kc">False</span><span class="p">,</span> <span class="n">file_location</span><span class="o">=</span><span class="n">EXAMPLE_FILE</span><span class="p">)</span>
</pre></div>
</div>
</div>
</section>
</section>
</section>
<section id="Model-Information">
<h4>Model Information<a class="headerlink" href="#Model-Information" title="Permalink to this heading"></a></h4>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> provides functions to access basic model information.</p>
<section id="File-information">
<h5>File information<a class="headerlink" href="#File-information" title="Permalink to this heading"></a></h5>
<p>Use the following methods to access the file name and file location</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[17]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Get the name of the connected model</span>
<span class="n">file_name</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">file_name</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Specify include_path argument to include the full path to the model</span>
<span class="n">full_file_name</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">(</span><span class="n">include_path</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">full_file_name</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Use .get_file_path to get only the path of the connected model</span>
<span class="n">file_path</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_path</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">file_path</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
file_name=&#39;pyCSI_example - v21.EDB&#39;

full_file_name=&#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI\\docs\\tutorials\\resources\\example_model\\pyCSI_example - v21.EDB&#39;

file_path=&#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI\\docs\\tutorials\\resources\\example_model\\&#39;

</pre></div></div>
</div>
</section>
<section id="Load-Cases,-Load-Patterns-and-Load-Combinations">
<h5>Load Cases, Load Patterns and Load Combinations<a class="headerlink" href="#Load-Cases,-Load-Patterns-and-Load-Combinations" title="Permalink to this heading"></a></h5>
<p>The following methods return information of the Load Cases, Load Patterns and Load Combinations defined in the model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[18]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Get all load cases defined in the model</span>
<span class="n">load_cases</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_load_cases</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">load_cases</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Get all load patterns defined in the model</span>
<span class="n">load_patterns</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_load_patterns</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">load_patterns</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Get all load combinations defined in the model</span>
<span class="n">load_combos</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_load_combos</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">load_combos</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
load_cases=[&#39;Dead&#39;, &#39;DX&#39;, &#39;DX_unscaled&#39;, &#39;DX-Drift&#39;, &#39;DXE&#39;, &#39;DXE-Drift&#39;, &#39;DY&#39;, &#39;DY_unscaled&#39;, &#39;DY-Drift&#39;, &#39;DYE&#39;, &#39;DYE-Drift&#39;, &#39;Live&#39;, &#39;Superdead&#39;, &#39;SX&#39;, &#39;Live Roof&#39;, &#39;SXN&#39;, &#39;SXP&#39;, &#39;SY&#39;, &#39;SYN&#39;, &#39;SYP&#39;, &#39;Modal&#39;]

load_patterns=[&#39;Dead&#39;, &#39;Live&#39;, &#39;Superdead&#39;, &#39;SX&#39;, &#39;Live Roof&#39;, &#39;SXN&#39;, &#39;SXP&#39;, &#39;SY&#39;, &#39;SYN&#39;, &#39;SYP&#39;]

load_combos=[&#39;1.2D+L+DXENV&#39;, &#39;1.2D+L+DYENV&#39;, &#39;(0.6-0.14Sds)D&#39;, &#39;(0.9D-0.2Sds)D&#39;, &#39;(1.0+0.14Sds)D&#39;, &#39;(1.0+0.105Sds)D+0.75L&#39;, &#39;(1.2D+0.2Sds)D+L&#39;, &#39;[ASD 1] D&#39;, &#39;[ASD 2] D+L&#39;, &#39;[ASD 3] D+0.75L+0.75Lr&#39;, &#39;[ASD 8.1] (1.0+0.14Sds)D+0.7DXENV&#39;, &#39;[ASD 8.1] (1.0+0.14Sds)D+0.7DXENV-Omega&#39;, &#39;[ASD 8.2] (1.0+0.14Sds)D+0.7DYENV&#39;, &#39;[ASD 8.2] (1.0+0.14Sds)D+0.7DYENV-Omega&#39;, &#39;[ASD 9.1] (1.0+0.105Sds)D+0.75L+0.525DXENV&#39;, &#39;[ASD 9.1] (1.0+0.105Sds)D+0.75L+0.525DXENV-Omega&#39;, &#39;[ASD 9.2] (1.0+0.105Sds)D+0.75L+0.525DYENV&#39;, &#39;[ASD 9.2] (1.0+0.105Sds)D+0.75L+0.525DYENV-Omega&#39;, &#39;[ASD 10.1] (0.6-0.14Sds)D+0.7DXENV&#39;, &#39;[ASD 10.1] (0.6-0.14Sds)D+0.7DXENV-Omega&#39;, &#39;[ASD 10.2] (0.6-0.14Sds)D+0.7DYENV&#39;, &#39;[ASD 10.2] (0.6-0.14Sds)D+0.7DYENV-Omega&#39;, &#39;[LRFD 1] 1.4D&#39;, &#39;[LRFD 2] 1.2D+1.6L+0.5Lr&#39;, &#39;[LRFD 2] 1.2D+1.6LR+0.5L&#39;, &#39;[LRFD 6.1] (1.2D+0.2Sds)D+L+DXENV&#39;, &#39;[LRFD 6.1] (1.2D+0.2Sds)D+L+DXENV-Omega&#39;, &#39;[LRFD 6.2] (1.2D+0.2Sds)D+L+DYENV&#39;, &#39;[LRFD 6.2] (1.2D+0.2Sds)D+L+DYENV-Omega&#39;, &#39;[LRFD 7.1] (0.9D-0.2Sds)D+DXENV&#39;, &#39;[LRFD 7.1] (0.9D-0.2Sds)D+DXENV-Omega&#39;, &#39;[LRFD 7.2] (0.9D-0.2Sds)D+DYENV&#39;, &#39;[LRFD 7.2] (0.9D-0.2Sds)D+DYENV-Omega&#39;, &#39;D+L&#39;, &#39;DXENV&#39;, &#39;DYENV&#39;]

</pre></div></div>
</div>
</section>
</section>
<section id="Model-Properties">
<h4>Model Properties<a class="headerlink" href="#Model-Properties" title="Permalink to this heading"></a></h4>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> gives access to different model properties, that allow to read and modify some of the model states.</p>
<section id="Locking-and-unlocking-the-model">
<h5>Locking and unlocking the model<a class="headerlink" href="#Locking-and-unlocking-the-model" title="Permalink to this heading"></a></h5>
<p>The lock state of the model can be modified through the <code class="docutils literal notranslate"><span class="pre">.lock</span></code> property. This Boolean represents the lock/unlocked state of the model. Set this property to <code class="docutils literal notranslate"><span class="pre">True</span></code> or <code class="docutils literal notranslate"><span class="pre">False</span></code> to modify the lock state of the model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[19]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Locking the model:&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">lock</span> <span class="o">=</span> <span class="kc">True</span> <span class="c1"># Locks the model. This is the same as clicking the lock button in the GUI</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">lock</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Locking the model:
model.lock=True

</pre></div></div>
</div>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[20]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><br/><span></span><span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Unlocking the model:&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">lock</span> <span class="o">=</span> <span class="kc">False</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">lock</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Unlocking the model:
model.lock=False
</pre></div></div>
</div>
</section>
<section id="Model-Units">
<h5>Model Units<a class="headerlink" href="#Model-Units" title="Permalink to this heading"></a></h5>
<p>ETABS stores the model units as integers. Each integer represents a different unit. To avoid the need of memorizing these integers, enumerator classes are provided to aid with the units assignment functions.</p>
<p>Import these classes from PyCSI:</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[21]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">TemperatureUnit</span>
<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">LengthUnit</span>
<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">ForceUnit</span>
<br/></pre></div>
</div>
</div>
<p>The <code class="docutils literal notranslate"><span class="pre">.force_unit</span></code>, <code class="docutils literal notranslate"><span class="pre">.length_unit</span></code> and <code class="docutils literal notranslate"><span class="pre">.temperature_unit</span></code> properties lets you access and modify the current units of the model</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[22]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Reading and changing the units of the model using the specific property</span>
<span class="n">model</span><span class="o">.</span><span class="n">force_unit</span> <span class="o">=</span> <span class="n">ForceUnit</span><span class="o">.</span><span class="n">KN</span> <span class="c1"># See ForceUnit.help() for available units</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">force_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="n">model</span><span class="o">.</span><span class="n">length_unit</span> <span class="o">=</span> <span class="n">LengthUnit</span><span class="o">.</span><span class="n">IN</span> <span class="c1"># See LengthUnit.help() for available units</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">length_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="n">model</span><span class="o">.</span><span class="n">temperature_unit</span> <span class="o">=</span> <span class="n">TemperatureUnit</span><span class="o">.</span><span class="n">FAHRENHEIT</span> <span class="c1"># See TemperatureUnit.help() for available units</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">temperature_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
model.force_unit=&#39;KN&#39;
model.length_unit=&#39;IN&#39;
model.temperature_unit=&#39;F&#39;
</pre></div></div>
</div>
<p>You can also use the <code class="docutils literal notranslate"><span class="pre">.set_units([force_unit,</span> <span class="pre">length_unit,</span> <span class="pre">temperature_unit])</span></code> method to specify all the output units in a single call. If any argument is not provided the default value is assumed</p>
<p><strong>Default values are: KIP, FEET and FAHRENHEIT</strong></p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[23]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">set_units</span><span class="p">(</span><span class="n">force_unit</span><span class="o">=</span><span class="n">ForceUnit</span><span class="o">.</span><span class="n">LBS</span><span class="p">,</span> <span class="n">length_unit</span><span class="o">=</span><span class="n">LengthUnit</span><span class="o">.</span><span class="n">IN</span><span class="p">)</span>  <span class="c1"># Set model units</span>

<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">force_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">length_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">temperature_unit</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span> <span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
model.force_unit=&#39;LB&#39;
model.length_unit=&#39;IN&#39;
model.temperature_unit=&#39;F&#39;
</pre></div></div>
</div>
</section>
<section id="Window-Visibility">
<h5>Window Visibility<a class="headerlink" href="#Window-Visibility" title="Permalink to this heading"></a></h5>
<div class="line-block">
<div class="line">The <code class="docutils literal notranslate"><span class="pre">.visible</span></code> property allows to modify the visibility of the current window.</div>
<div class="line">When a model is hidden, it is not visible either on the screen or in the Windows Taskbar, therefore all operations and modifications of the model are made in the background, with no update to the software graphics.</div>
</div>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[24]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">visible</span> <span class="o">=</span> <span class="kc">False</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Window is hidden&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Window is hidden
</pre></div></div>
</div>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[25]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">visible</span> <span class="o">=</span> <span class="kc">True</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Window is visible&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Window is visible
</pre></div></div>
</div>
</section>
</section>
<section id="File-Property">
<h4>File Property<a class="headerlink" href="#File-Property" title="Permalink to this heading"></a></h4>
<p>The <code class="docutils literal notranslate"><span class="pre">.file</span></code> property gives access to the File Menu commands. The following functions are available:</p>
<section id="Save-model">
<h5>Save model<a class="headerlink" href="#Save-model" title="Permalink to this heading"></a></h5>
<p>The <code class="docutils literal notranslate"><span class="pre">.file.save()</span></code> method saves the model with the current name and location.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[26]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">file</span><span class="o">.</span><span class="n">save</span><span class="p">()</span> <span class="c1"># Save current model</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Model </span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span><span class="si">}</span><span class="s1"> saved!&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Model pyCSI_example - v21.$et saved!
</pre></div></div>
</div>
</section>
<section id="Save-model-in-a-different-location">
<h5>Save model in a different location<a class="headerlink" href="#Save-model-in-a-different-location" title="Permalink to this heading"></a></h5>
<p>Provide the arguments <code class="docutils literal notranslate"><span class="pre">file_name</span></code> or <code class="docutils literal notranslate"><span class="pre">path</span></code> to the <code class="docutils literal notranslate"><span class="pre">.file.save()</span></code> method to save the model with a new name or a different folder, respectively.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[27]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Get filename and location for backup model</span>
<span class="n">new_file_name</span> <span class="o">=</span> <span class="n">EXAMPLE_NAME</span><span class="p">[:</span><span class="o">-</span><span class="mi">4</span><span class="p">]</span> <span class="o">+</span> <span class="s1">&#39;-backup.EDB&#39;</span>
<span class="n">new_location</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">EXAMPLE_LOCATION</span><span class="p">,</span> <span class="s1">&#39;_backup&#39;</span><span class="p">])</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># Create backup folder</span>
    <span class="n">os</span><span class="o">.</span><span class="n">mkdir</span><span class="p">(</span><span class="n">new_location</span><span class="p">)</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Creating backup folder&#39;</span><span class="p">)</span>
<span class="k">except</span> <span class="ne">FileExistsError</span><span class="p">:</span>
    <span class="c1"># If backup folder already exists, do nothing</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Backup folder already exists&#39;</span><span class="p">)</span>

<span class="c1"># Save model using new file name and location</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Saving model backup&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">file</span><span class="o">.</span><span class="n">save</span><span class="p">(</span><span class="n">file_name</span><span class="o">=</span><span class="n">new_file_name</span><span class="p">,</span> <span class="n">path</span> <span class="o">=</span> <span class="n">new_location</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Backup folder already exists
Saving model backup
</pre></div></div>
</div>
</section>
<section id="Start-a-new-model">
<h5>Start a new model<a class="headerlink" href="#Start-a-new-model" title="Permalink to this heading"></a></h5>
<p>To start a new blank model use the <code class="docutils literal notranslate"><span class="pre">.file.new_model()</span></code>.</p>
<p><strong>Make sure to save your model before running this method</strong></p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[28]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Starting new model&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">file</span><span class="o">.</span><span class="n">new_model</span><span class="p">()</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Starting new model
</pre></div></div>
</div>
</section>
<section id="Open-an-existing-model">
<h5>Open an existing model<a class="headerlink" href="#Open-an-existing-model" title="Permalink to this heading"></a></h5>
<p>To open an existing model in the current window use the <code class="docutils literal notranslate"><span class="pre">.file.open_file(file)</span></code> method.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">file</span></code> argument must contain the full path and filename of the existing model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[29]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Opening </span><span class="si">{</span><span class="n">EXAMPLE_NAME</span><span class="si">}</span><span class="s1"> file&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">file</span><span class="o">.</span><span class="n">open_file</span><span class="p">(</span><span class="n">file</span><span class="o">=</span><span class="n">EXAMPLE_FILE</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Opening pyCSI_example - v21.EDB file
Successfully connected to pyCSI_example - v21.EDB
</pre></div></div>
</div>
</section>
</section>
<section id="Analysis-Property">
<h4>Analysis Property<a class="headerlink" href="#Analysis-Property" title="Permalink to this heading"></a></h4>
<p>The <code class="docutils literal notranslate"><span class="pre">.analysis</span></code> property gives access to the Analyze menu commands. The following functions are available:</p>
<section id="Set-load-cases-to-run">
<h5>Set load cases to run<a class="headerlink" href="#Set-load-cases-to-run" title="Permalink to this heading"></a></h5>
<p>Use <code class="docutils literal notranslate"><span class="pre">.analysis.set_load_cases_to_run()</span></code> to set the load cases to Run / Do not run.</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[30]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">set_load_cases_to_run</span><span class="p">(</span><span class="n">run</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>  <span class="c1"># Set all load cases to Run</span>
<span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">set_load_cases_to_run</span><span class="p">(</span><span class="n">run</span><span class="o">=</span><span class="kc">False</span><span class="p">)</span>  <span class="c1"># Set all load cases to Do not Run</span>
<br/></pre></div>
</div>
</div>
<p>If a list of load cases is provided to the <code class="docutils literal notranslate"><span class="pre">load_cases</span></code> argument, then the Run/Do not Run flag is set only for these specific load cases:</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[31]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">load_cases_to_run</span> <span class="o">=</span> <span class="p">[</span><span class="s1">&#39;Dead&#39;</span><span class="p">,</span> <span class="s1">&#39;Superdead&#39;</span><span class="p">,</span> <span class="s1">&#39;Live&#39;</span><span class="p">,</span> <span class="s1">&#39;Live Roof&#39;</span><span class="p">,</span> <span class="s1">&#39;DX&#39;</span><span class="p">,</span> <span class="s1">&#39;DY&#39;</span><span class="p">]</span>
<span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">set_load_cases_to_run</span><span class="p">(</span><span class="n">run</span><span class="o">=</span><span class="kc">True</span><span class="p">,</span> <span class="n">load_cases</span><span class="o">=</span><span class="n">load_cases_to_run</span><span class="p">)</span>  <span class="c1"># Set specified load cases to Run</span>
<br/></pre></div>
</div>
</div>
</section>
<section id="Run-analysis">
<h5>Run analysis<a class="headerlink" href="#Run-analysis" title="Permalink to this heading"></a></h5>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.analysis.run_analysis()</span></code> method to start the analysis of the model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[32]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">run_analysis</span><span class="p">()</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Running analysis...
Analysis finished!
</pre></div></div>
</div>
</section>
<section id="Delete-analysis-results">
<h5>Delete analysis results<a class="headerlink" href="#Delete-analysis-results" title="Permalink to this heading"></a></h5>
<p>Once the model is run, use the <code class="docutils literal notranslate"><span class="pre">.analysis.delete_results([load_cases])</span></code> method to delete results of specified load cases.</p>
<p>If the <code class="docutils literal notranslate"><span class="pre">load_cases</span></code> argument is not provided, then the results for all load cases will be deleted.</p>
<div class="nbinput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[33]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">delete_results</span><span class="p">(</span><span class="n">load_cases</span><span class="o">=</span><span class="p">[</span><span class="s1">&#39;DY&#39;</span><span class="p">])</span>
<br/></pre></div>
</div>
</div>
</section>
<section id="Close-the-model">
<h5>Close the model<a class="headerlink" href="#Close-the-model" title="Permalink to this heading"></a></h5>
<p>Finally, to close a model use the .<code class="docutils literal notranslate"><span class="pre">close_application([save_model])</span></code> method.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[34]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Set save_model to True to save before closing, default is True</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Closing model&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">close_application</span><span class="p">(</span><span class="n">save_model</span><span class="o">=</span><span class="kc">False</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Closing model
</pre></div></div>
</div>
</section>
</section>
<section id="Next--&gt;-Table-Operations">
<h4>Next -&gt; <a class="reference internal" href="index.html#document-notebooks/3_Table_Operations"><span class="doc">Table Operations</span></a><a class="headerlink" href="#Next-->-Table-Operations" title="Permalink to this heading"></a></h4>
<p><strong>REMEMBER to shut down the Kernel before leaving</strong></p>
<p>Click <code class="docutils literal notranslate"><span class="pre">Kernel</span> <span class="pre">-&gt;</span> <span class="pre">Shut</span> <span class="pre">Down</span> <span class="pre">Kernel</span></code></p>
<section id="Contact">
<h5>Contact<a class="headerlink" href="#Contact" title="Permalink to this heading"></a></h5>
<p>For questions or comments please reach out to:</p>
<ul class="simple">
<li><p>Luis Pancardo: <a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Daniel Gaspar: <a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>
</section>
<span id="document-notebooks/3_Table_Operations"></span><section id="3.-Table-Operations">
<h3>3. Table Operations<a class="headerlink" href="#3.-Table-Operations" title="Permalink to this heading"></a></h3>
<p><em>This is a Jupyter Notebook file, make sure to run all the cells in the presented order to avoid any errors</em></p>
<p>This tutorial details how to retrieve and modify data from ETABS model DataBase Tables using <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code>. This example uses an ETABS model; however, connecting to a SAP2000 or SAFE model is done by changing only the ETABSmodel class for the desired software.</p>
<section id="Opening-example-model">
<h4>Opening example model<a class="headerlink" href="#Opening-example-model" title="Permalink to this heading"></a></h4>
<p>See the <a class="reference internal" href="index.html#document-notebooks/2_Basic_functions"><span class="doc">Basic Functions</span></a> tutorial for details of the following code</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[1]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Python packages imports</span>
<span class="kn">import</span> <span class="nn">os</span>
<span class="kn">import</span> <span class="nn">sys</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># PyCSI import</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>

<span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
    <span class="c1">###################################################################</span>
    <span class="c1"># The following lines are only necessary for these tutorials</span>
    <span class="kn">from</span> <span class="nn">pathlib</span> <span class="kn">import</span> <span class="n">Path</span>
    <span class="n">pyCSI_dir</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">Path</span><span class="p">(</span><span class="n">os</span><span class="o">.</span><span class="n">getcwd</span><span class="p">())</span><span class="o">.</span><span class="n">parents</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="n">os</span><span class="o">.</span><span class="n">chdir</span><span class="p">(</span><span class="n">pyCSI_dir</span><span class="p">)</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>
    <span class="c1">###################################################################</span>

<span class="c1"># example_model location</span>
<span class="c1"># DO NOT MODIFY THE FOLLOWING LINES</span>
<span class="n">VERSION</span> <span class="o">=</span> <span class="mi">21</span>
<span class="n">EXAMPLE_LOCATION</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">pyCSI_dir</span><span class="p">,</span> <span class="s1">&#39;docs&#39;</span><span class="p">,</span> <span class="s1">&#39;tutorials&#39;</span><span class="p">,</span> <span class="s1">&#39;resources&#39;</span><span class="p">,</span> <span class="s1">&#39;example_model&#39;</span><span class="p">])</span>
<span class="n">EXAMPLE_NAME</span> <span class="o">=</span> <span class="s1">&#39;pyCSI_example - v&#39;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">VERSION</span><span class="p">)</span> <span class="o">+</span> <span class="s1">&#39;.EDB&#39;</span>
<span class="n">EXAMPLE_FILE</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">sep</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">EXAMPLE_LOCATION</span><span class="p">,</span> <span class="n">EXAMPLE_NAME</span><span class="p">])</span>
<span class="n">open_file</span> <span class="o">=</span> <span class="kc">False</span>  <span class="c1"># Flag to be used in the next step</span>

<span class="n">model</span> <span class="o">=</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">ETABSModel</span><span class="p">(</span><span class="n">version</span><span class="o">=</span><span class="n">VERSION</span><span class="p">)</span>
<span class="k">try</span><span class="p">:</span>
    <span class="c1"># Calling get_model() with no arguments connects to an active model</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">()</span>
    <span class="n">file_name</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span>  <span class="c1"># Get the name of the connected model</span>

    <span class="c1"># Check that the connected model is the pyCSI_example - v21.EDB file</span>
    <span class="c1"># If not, set the flag to open the model in the next step</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="n">file_name</span> <span class="o">==</span> <span class="n">EXAMPLE_NAME</span><span class="p">:</span>
        <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Not connected to Example Model&#39;</span><span class="p">)</span>
        <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>

<span class="k">except</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">APIConnectionError</span><span class="p">:</span>
    <span class="c1"># If no active model is found, an Attribute error is raised</span>
    <span class="c1"># Set the flag to open the model in the next step</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;No active model found&#39;</span><span class="p">)</span>
    <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>

<span class="k">if</span> <span class="n">open_file</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Opening example model&#39;</span><span class="p">)</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">(</span><span class="n">active_model</span><span class="o">=</span><span class="kc">False</span><span class="p">,</span> <span class="n">file_location</span><span class="o">=</span><span class="n">EXAMPLE_FILE</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>

####################################################################
DEGENKOLB ENGINEERS
You are using PyCSI v0.1
Questions or comments contact Luis Pancardo
####################################################################

No active model found
Opening example model
Successfully connected to pyCSI_example - v21.EDB
</pre></div></div>
</div>
</section>
<section id="Table-property">
<h4>Table property<a class="headerlink" href="#Table-property" title="Permalink to this heading"></a></h4>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> provides the <code class="docutils literal notranslate"><span class="pre">.tables</span></code> property to access all the DataBase Table methods. The following sections detail the available methods.</p>
</section>
<section id="Get-available-tables-in-the-model">
<h4>Get available tables in the model<a class="headerlink" href="#Get-available-tables-in-the-model" title="Permalink to this heading"></a></h4>
<p>ETABS has a large number of tables, each of which has a unique Table Key Identifier.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">.tables.get_available_tables()</span></code> method allows one to get a list that contains the Table Keys of all the available tables in the model. You can use these keys to access the table data.</p>
<p><strong>Note</strong>: This method list the tables that contain data at the moment of the request. This means that if no data exists for a specific table, for example the “Beam Forces” when the model is not run, then this Table Key will not appear in the returned list.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[2]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Unlock the model</span>
<span class="n">model</span><span class="o">.</span><span class="n">lock</span> <span class="o">=</span> <span class="kc">False</span>

<span class="c1"># Available tables when model is unlocked</span>
<span class="n">table_names</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_available_tables</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Found </span><span class="si">{</span><span class="nb">len</span><span class="p">(</span><span class="n">table_names</span><span class="p">)</span><span class="si">}</span><span class="s1"> available tables when model is unlocked&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Start analysis</span>
<span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">run_analysis</span><span class="p">()</span>

<span class="c1"># Available tables when model is locked</span>
<span class="n">table_names</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_available_tables</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Found </span><span class="si">{</span><span class="nb">len</span><span class="p">(</span><span class="n">table_names</span><span class="p">)</span><span class="si">}</span><span class="s1"> available tables when model is run&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="c1"># Some of the available tables</span>
<span class="n">n</span> <span class="o">=</span> <span class="mi">20</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;First </span><span class="si">{</span><span class="n">n</span><span class="si">}</span><span class="s1"> available tables&#39;</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="o">*</span><span class="n">table_names</span><span class="p">[:</span><span class="n">n</span><span class="p">],</span> <span class="n">sep</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Found 100 available tables when model is unlocked

Running analysis...
Analysis finished!
Found 143 available tables when model is run

First 20 available tables
Analysis Messages
Analysis Options - Active Degrees of Freedom
Analysis Options - Analysis Model for Nonlinear Hinges
Analysis Options - Automatic Mesh Settings for Floors
Analysis Options - Automatic Rectangular Mesh Options for Walls
Analysis Options - Cracking Analysis Options
Analysis Options - Design and Response Recovery Options
Analysis Options - SAPFire Options
Area Assignments - Additional Mass
Area Assignments - Auto Edge Constraints
Area Assignments - Diaphragms
Area Assignments - Floor Auto Mesh Options
Area Assignments - Insertion Point
Area Assignments - Local Axes
Area Assignments - Section Properties
Area Assignments - Summary
Area Load Assignments - Uniform
Area Section Property Definitions - Summary
Assembled Joint Masses
Base Reactions

</pre></div></div>
</div>
</section>
<section id="Accessing-table-data">
<h4>Accessing table data<a class="headerlink" href="#Accessing-table-data" title="Permalink to this heading"></a></h4>
<p>You can access the data of a DataBase table only by providing its Table Key.</p>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.tables.get_table_dataframe(table_key)</span></code> to retrieve the data of a table. The data is provided in a Pandas DataFrame format.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[3]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">TABLE_KEY</span> <span class="o">=</span> <span class="s1">&#39;Story Forces&#39;</span>
<span class="n">story_forces</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">story_forces</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Story Forces
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Story</th>
      <th>OutputCase</th>
      <th>CaseType</th>
      <th>Location</th>
      <th>P</th>
      <th>VX</th>
      <th>VY</th>
      <th>T</th>
      <th>MX</th>
      <th>MY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Roof</td>
      <td>Dead</td>
      <td>LinStatic</td>
      <td>Top</td>
      <td>814850.63</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4.400193e+08</td>
      <td>-664918116</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Roof</td>
      <td>Dead</td>
      <td>LinStatic</td>
      <td>Bottom</td>
      <td>937486.74</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.062428e+08</td>
      <td>-764989183</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Roof</td>
      <td>Live</td>
      <td>LinStatic</td>
      <td>Top</td>
      <td>997360.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.385744e+08</td>
      <td>-813845760</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Roof</td>
      <td>Live</td>
      <td>LinStatic</td>
      <td>Bottom</td>
      <td>997360.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.385744e+08</td>
      <td>-813845760</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Roof</td>
      <td>Superdead</td>
      <td>LinStatic</td>
      <td>Top</td>
      <td>623350.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>3.366090e+08</td>
      <td>-508653600</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>123</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6L+0.5Lr</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>15103590.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>8.155939e+09</td>
      <td>-12324530154</td>
    </tr>
    <tr>
      <th>124</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6LR+0.5L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>10563715.21</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.704406e+09</td>
      <td>-8619991610</td>
    </tr>
    <tr>
      <th>125</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6LR+0.5L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>10715206.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.786212e+09</td>
      <td>-8743608810</td>
    </tr>
    <tr>
      <th>126</th>
      <td>Level 1</td>
      <td>D+L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>10110150.86</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.459481e+09</td>
      <td>-8249883105</td>
    </tr>
    <tr>
      <th>127</th>
      <td>Level 1</td>
      <td>D+L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>10218359.20</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.517914e+09</td>
      <td>-8338181105</td>
    </tr>
  </tbody>
</table>
<p>128 rows × 10 columns</p>
</div></div>
</div>
<section id="Getting-all-fields-in-the-table">
<h5>Getting all fields in the table<a class="headerlink" href="#Getting-all-fields-in-the-table" title="Permalink to this heading"></a></h5>
<p>By default, ETABS omits columns with no data in the table. For example, The ‘Step Type’ column on the Story Forces table is not provided if there is no Response Spectrum Load Case.</p>
<p>To get all the headers in the table, regardless of its content, provide the argument <code class="docutils literal notranslate"><span class="pre">include_all_headers</span> <span class="pre">=</span> <span class="pre">True</span></code> to the <code class="docutils literal notranslate"><span class="pre">.tables.get_table_dataframe()</span></code> method.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[4]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">TABLE_KEY</span> <span class="o">=</span> <span class="s1">&#39;Story Forces&#39;</span>
<span class="n">story_forces</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">,</span> <span class="n">include_all_headers</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">story_forces</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Story Forces
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Story</th>
      <th>OutputCase</th>
      <th>CaseType</th>
      <th>StepType</th>
      <th>StepNumber</th>
      <th>StepLabel</th>
      <th>Location</th>
      <th>P</th>
      <th>VX</th>
      <th>VY</th>
      <th>T</th>
      <th>MX</th>
      <th>MY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Roof</td>
      <td>Dead</td>
      <td>LinStatic</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Top</td>
      <td>814850.63</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4.400193e+08</td>
      <td>-664918116</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Roof</td>
      <td>Dead</td>
      <td>LinStatic</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Bottom</td>
      <td>937486.74</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.062428e+08</td>
      <td>-764989183</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Roof</td>
      <td>Live</td>
      <td>LinStatic</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Top</td>
      <td>997360.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.385744e+08</td>
      <td>-813845760</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Roof</td>
      <td>Live</td>
      <td>LinStatic</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Bottom</td>
      <td>997360.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.385744e+08</td>
      <td>-813845760</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Roof</td>
      <td>Superdead</td>
      <td>LinStatic</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Top</td>
      <td>623350.00</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>3.366090e+08</td>
      <td>-508653600</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>123</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6L+0.5Lr</td>
      <td>Combination</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Bottom</td>
      <td>15103590.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>8.155939e+09</td>
      <td>-12324530154</td>
    </tr>
    <tr>
      <th>124</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6LR+0.5L</td>
      <td>Combination</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Top</td>
      <td>10563715.21</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.704406e+09</td>
      <td>-8619991610</td>
    </tr>
    <tr>
      <th>125</th>
      <td>Level 1</td>
      <td>[LRFD 2] 1.2D+1.6LR+0.5L</td>
      <td>Combination</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Bottom</td>
      <td>10715206.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.786212e+09</td>
      <td>-8743608810</td>
    </tr>
    <tr>
      <th>126</th>
      <td>Level 1</td>
      <td>D+L</td>
      <td>Combination</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Top</td>
      <td>10110150.86</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.459481e+09</td>
      <td>-8249883105</td>
    </tr>
    <tr>
      <th>127</th>
      <td>Level 1</td>
      <td>D+L</td>
      <td>Combination</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Bottom</td>
      <td>10218359.20</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5.517914e+09</td>
      <td>-8338181105</td>
    </tr>
  </tbody>
</table>
<p>128 rows × 13 columns</p>
</div></div>
</div>
</section>
<section id="Get-data-from-a-specific-group">
<h5>Get data from a specific group<a class="headerlink" href="#Get-data-from-a-specific-group" title="Permalink to this heading"></a></h5>
<p>When using ETABS, you can get table results only for the objects you have selected at the moment. You can achieve a similar behavior by providing the name of an ETABS group in the <code class="docutils literal notranslate"><span class="pre">group</span></code> argument. Doing this, the returned table will contain only the data for the objects in the specified group.</p>
<p>The example model has a defined group, <code class="docutils literal notranslate"><span class="pre">Roof</span> <span class="pre">cols</span> <span class="pre">GL</span> <span class="pre">4</span></code>, which contains only the columns at grid line 4 located at the Roof level. The following code gets the frame properties for these specific columns.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[5]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">TABLE_KEY</span> <span class="o">=</span> <span class="s1">&#39;Frame Assignments - Summary&#39;</span>
<span class="n">frame_assignments</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">,</span> <span class="n">group</span><span class="o">=</span><span class="s1">&#39;Roof cols GL 4&#39;</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">frame_assignments</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Frame Assignments - Summary
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Story</th>
      <th>Label</th>
      <th>UniqueName</th>
      <th>Type</th>
      <th>Length</th>
      <th>AnalysisSect</th>
      <th>DesignSect</th>
      <th>AxisAngle</th>
      <th>MaxStaSpcg</th>
      <th>MinNumSta</th>
      <th>Releases</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Roof</td>
      <td>C4</td>
      <td>4</td>
      <td>Column</td>
      <td>204</td>
      <td>W36X361</td>
      <td>W36X361</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>3</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Roof</td>
      <td>C8</td>
      <td>8</td>
      <td>Column</td>
      <td>204</td>
      <td>W36X361</td>
      <td>W36X361</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>3</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Roof</td>
      <td>C12</td>
      <td>12</td>
      <td>Column</td>
      <td>204</td>
      <td>W36X361</td>
      <td>W36X361</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>3</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Roof</td>
      <td>C16</td>
      <td>16</td>
      <td>Column</td>
      <td>204</td>
      <td>W36X361</td>
      <td>W36X361</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>3</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Roof</td>
      <td>C20</td>
      <td>20</td>
      <td>Column</td>
      <td>204</td>
      <td>W36X361</td>
      <td>W36X361</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>3</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div></div>
</div>
</section>
<section id="Get-data-from-specific-load-patterns,-load-cases-and-load-combos">
<h5>Get data from specific load patterns, load cases and load combos<a class="headerlink" href="#Get-data-from-specific-load-patterns,-load-cases-and-load-combos" title="Permalink to this heading"></a></h5>
<p>ETABS gives the option to get table data for specific Load Patterns (LPs), Load Cases (LCs) and Load Combinations (LCombos) through its ‘Show Tables’ format.</p>
<p><img alt="Show Tables Format" class="no-scaled-link" src="notebooks/....imagestutorialsshow_tables.png" style="width: 600px;" /></p>
<p>In <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code>, you can achieve this by modifying the <code class="docutils literal notranslate"><span class="pre">.tables.load_patterns</span></code>, <code class="docutils literal notranslate"><span class="pre">.tables.load_cases</span></code> or <code class="docutils literal notranslate"><span class="pre">.tables.load_combos</span></code> properties.</p>
<p>These properties accept the following values: * A list containing the names of the LPs, LCs or LCombos to be included in the tables * ‘all’ to select all defined LPs, LCs or LCombos * None to not include any LP, LC or LCombo</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[6]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_patterns</span> <span class="o">=</span> <span class="s1">&#39;all&#39;</span>  <span class="c1"># Include all load patterns</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_patterns</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_cases</span> <span class="o">=</span> <span class="kc">None</span>  <span class="c1"># Do not include any load case in the table</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_cases</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>

<span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_combos</span> <span class="o">=</span> <span class="p">[</span><span class="s1">&#39;[ASD 2] D+L&#39;</span><span class="p">,</span> <span class="s1">&#39;[LRFD 1] 1.4D&#39;</span><span class="p">]</span>  <span class="c1"># Include only specified load combinations</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_combos</span><span class="si">=}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
<br/><br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
model.tables.load_patterns=[&#39;Dead&#39;, &#39;Live&#39;, &#39;Superdead&#39;, &#39;SX&#39;, &#39;Live Roof&#39;, &#39;SXN&#39;, &#39;SXP&#39;, &#39;SY&#39;, &#39;SYN&#39;, &#39;SYP&#39;]

model.tables.load_cases=[]

model.tables.load_combos=[&#39;[ASD 2] D+L&#39;, &#39;[LRFD 1] 1.4D&#39;]

</pre></div></div>
</div>
<p>All subsequent calls to .tables.get_table_dataframe() after assigning a value to the .load_patterns, .load_cases or .load_combinations properties will contain the specified LPs, LCs and LCombos.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[7]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">TABLE</span> <span class="o">=</span> <span class="s1">&#39;Story Forces&#39;</span>
<span class="n">story_forces</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="n">TABLE</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">TABLE_KEY</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">story_forces</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Frame Assignments - Summary
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Story</th>
      <th>OutputCase</th>
      <th>CaseType</th>
      <th>Location</th>
      <th>P</th>
      <th>VX</th>
      <th>VY</th>
      <th>T</th>
      <th>MX</th>
      <th>MY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Roof</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>2435560.63</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1315202742</td>
      <td>-1987417476</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Roof</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>2558196.74</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1381426242</td>
      <td>-2087488543</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Roof</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Top</td>
      <td>2013480.89</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1087279678</td>
      <td>-1643000403</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Roof</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>2185171.44</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1179992578</td>
      <td>-1783099896</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Level 3</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>4993757.38</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>2696628983</td>
      <td>-4074906019</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Level 3</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>5116393.49</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>2762852483</td>
      <td>-4174977086</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Level 3</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Top</td>
      <td>4198652.33</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>2267272256</td>
      <td>-3426100299</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Level 3</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>4370342.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>2359985156</td>
      <td>-3566199792</td>
    </tr>
    <tr>
      <th>8</th>
      <td>Level 2</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>7551954.12</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4078055225</td>
      <td>-6162394562</td>
    </tr>
    <tr>
      <th>9</th>
      <td>Level 2</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>7674590.23</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4144278725</td>
      <td>-6262465628</td>
    </tr>
    <tr>
      <th>10</th>
      <td>Level 2</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Top</td>
      <td>6383823.77</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>3447264835</td>
      <td>-5209200194</td>
    </tr>
    <tr>
      <th>11</th>
      <td>Level 2</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>6555514.32</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>3539977735</td>
      <td>-5349299688</td>
    </tr>
    <tr>
      <th>12</th>
      <td>Level 1</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Top</td>
      <td>10110150.86</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5459481466</td>
      <td>-8249883105</td>
    </tr>
    <tr>
      <th>13</th>
      <td>Level 1</td>
      <td>[ASD 2] D+L</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>10218359.20</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>5517913966</td>
      <td>-8338181105</td>
    </tr>
    <tr>
      <th>14</th>
      <td>Level 1</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Top</td>
      <td>8568995.21</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4627257413</td>
      <td>-6992300090</td>
    </tr>
    <tr>
      <th>15</th>
      <td>Level 1</td>
      <td>[LRFD 1] 1.4D</td>
      <td>Combination</td>
      <td>Bottom</td>
      <td>8720486.88</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>4709062913</td>
      <td>-7115917290</td>
    </tr>
  </tbody>
</table>
</div></div>
</div>
</section>
</section>
<section id="Edit-DataBase-Tables">
<h4>Edit DataBase Tables<a class="headerlink" href="#Edit-DataBase-Tables" title="Permalink to this heading"></a></h4>
<p><strong>Coming soon…</strong></p>
</section>
<section id="Next--&gt;-Group-Objects">
<h4>Next -&gt; <a class="reference internal" href="index.html#document-notebooks/4_Group_Methods"><span class="doc">Group Objects</span></a><a class="headerlink" href="#Next-->-Group-Objects" title="Permalink to this heading"></a></h4>
<p><strong>REMEMBER to shut down the Kernel before leaving</strong></p>
<p>Click <code class="docutils literal notranslate"><span class="pre">Kernel</span> <span class="pre">-&gt;</span> <span class="pre">Shut</span> <span class="pre">Down</span> <span class="pre">Kernel</span></code></p>
<section id="Contact">
<h5>Contact<a class="headerlink" href="#Contact" title="Permalink to this heading"></a></h5>
<p>For questions or comments please reach out to:</p>
<ul class="simple">
<li><p>Luis Pancardo: <a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Daniel Gaspar: <a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>
</section>
<span id="document-notebooks/4_Group_Methods"></span><section id="4.-Group-Methods">
<h3>4. Group Methods<a class="headerlink" href="#4.-Group-Methods" title="Permalink to this heading"></a></h3>
<p><em>This is a Jupyter Notebook file, make sure to run all the cells in the presented order to avoid any errors</em></p>
<p>This tutorial details how to work with groups in ETABS using <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code>. This example uses an ETABS model; however, connecting to a SAP2000 or SAFE model is done by changing only the ETABSmodel class for the desired software.</p>
<section id="Opening-example-model">
<h4>Opening example model<a class="headerlink" href="#Opening-example-model" title="Permalink to this heading"></a></h4>
<p>See the <a class="reference internal" href="index.html#document-notebooks/2_Basic_functions"><span class="doc">Basic Functions</span></a> tutorial for details of the following code</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[1]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Python packages imports</span>
<span class="kn">import</span> <span class="nn">os</span>
<span class="kn">import</span> <span class="nn">sys</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># PyCSI import</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>

<span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
    <span class="c1">###################################################################</span>
    <span class="c1"># The following lines are only necessary for these tutorials</span>
    <span class="kn">from</span> <span class="nn">pathlib</span> <span class="kn">import</span> <span class="n">Path</span>
    <span class="n">pyCSI_dir</span> <span class="o">=</span> <span class="n">Path</span><span class="o">.</span><span class="n">cwd</span><span class="p">()</span><span class="o">.</span><span class="n">parents</span><span class="p">[</span><span class="mi">2</span><span class="p">]</span>
    <span class="n">os</span><span class="o">.</span><span class="n">chdir</span><span class="p">(</span><span class="n">pyCSI_dir</span><span class="p">)</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>
    <span class="c1">###################################################################</span>

<span class="c1"># example_model location</span>
<span class="c1"># DO NOT MODIFY THE FOLLOWING LINES</span>
<span class="n">VERSION</span> <span class="o">=</span> <span class="mi">21</span>
<span class="n">EXAMPLE_LOCATION</span> <span class="o">=</span> <span class="n">pyCSI_dir</span><span class="o">.</span><span class="n">joinpath</span><span class="p">(</span><span class="s1">&#39;docs&#39;</span><span class="p">,</span> <span class="s1">&#39;tutorials&#39;</span><span class="p">,</span> <span class="s1">&#39;resources&#39;</span><span class="p">,</span> <span class="s1">&#39;example_model&#39;</span><span class="p">)</span>
<span class="n">EXAMPLE_NAME</span> <span class="o">=</span> <span class="s1">&#39;pyCSI_example - v&#39;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">VERSION</span><span class="p">)</span> <span class="o">+</span> <span class="s1">&#39;.EDB&#39;</span>
<span class="n">EXAMPLE_FILE</span> <span class="o">=</span> <span class="n">EXAMPLE_LOCATION</span><span class="o">.</span><span class="n">joinpath</span><span class="p">(</span><span class="n">EXAMPLE_NAME</span><span class="p">)</span>
<span class="n">open_file</span> <span class="o">=</span> <span class="kc">False</span>  <span class="c1"># Flag to be used in the next step</span>

<span class="n">model</span> <span class="o">=</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">ETABSModel</span><span class="p">(</span><span class="n">version</span><span class="o">=</span><span class="n">VERSION</span><span class="p">)</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># Calling get_model() with no arguments connects to an active model</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">()</span>
    <span class="n">file_name</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span>  <span class="c1"># Get the name of the connected model</span>

    <span class="c1"># Check that the connected model is the pyCSI_example - v21.EDB file</span>
    <span class="c1"># If not, set the flag to open the model in the next step</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="n">file_name</span> <span class="o">==</span> <span class="n">EXAMPLE_NAME</span><span class="p">:</span>
        <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Not connected to Example Model&#39;</span><span class="p">)</span>
        <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>

<span class="k">except</span> <span class="n">pyCSI</span><span class="o">.</span><span class="n">APIConnectionError</span><span class="p">:</span>
    <span class="c1"># If no active model is found, an Attribute error is raised</span>
    <span class="c1"># Set the flag to open the model in the next step</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;No active model found&#39;</span><span class="p">)</span>
    <span class="n">open_file</span> <span class="o">=</span> <span class="kc">True</span>

<span class="k">if</span> <span class="n">open_file</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Opening example model&#39;</span><span class="p">)</span>
    <span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">(</span><span class="n">active_model</span><span class="o">=</span><span class="kc">False</span><span class="p">,</span> <span class="n">file_location</span><span class="o">=</span><span class="n">EXAMPLE_FILE</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>

####################################################################
DEGENKOLB ENGINEERS
You are using PyCSI v0.1
Questions or comments contact Luis Pancardo
####################################################################

No active model found
Opening example model
Successfully connected to pyCSI_example - v21.EDB
</pre></div></div>
</div>
</section>
<section id="Group-Property">
<h4>Group Property<a class="headerlink" href="#Group-Property" title="Permalink to this heading"></a></h4>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> provides the <code class="docutils literal notranslate"><span class="pre">.groups</span></code> property. This property gives access to different methods to work with groups within ETABS. The following sections detail the available methods.</p>
<section id="Create-Group">
<h5>Create Group<a class="headerlink" href="#Create-Group" title="Permalink to this heading"></a></h5>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.create(group_name)</span></code> method to define a new, empty group in the model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[2]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;PyCSI Group&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">create</span><span class="p">(</span><span class="n">group_name</span><span class="o">=</span><span class="n">GROUP</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">GROUP</span><span class="w"> </span><span class="si">= }</span><span class="s1"> created.&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
GROUP = &#39;PyCSI Group&#39; created.
</pre></div></div>
</div>
</section>
<section id="Get-all-defined-groups-in-the-model">
<h5>Get all defined groups in the model<a class="headerlink" href="#Get-all-defined-groups-in-the-model" title="Permalink to this heading"></a></h5>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.names</span></code> method to get a list with all the group names currently defined in the model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[3]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="n">group_names</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">names</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Group Names:</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">,</span> <span class="o">*</span><span class="n">group_names</span><span class="p">,</span> <span class="n">sep</span><span class="o">=</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Group Names:

Roof cols GL 4
PyCSI Group
All
SMF
</pre></div></div>
</div>
</section>
<section id="Adding-objects-to-a-group">
<h5>Adding objects to a group<a class="headerlink" href="#Adding-objects-to-a-group" title="Permalink to this heading"></a></h5>
<p><code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> provides different methods to add or remove objects to a group. To achieve this, you must first identify the objects you want to assign to the group.</p>
<section id="What-is-an-object?">
<h6>What is an object?<a class="headerlink" href="#What-is-an-object?" title="Permalink to this heading"></a></h6>
<p>CSI software uses objects to represent different structural elements in an analysis model.</p>
<p>The main object types are: * <code class="docutils literal notranslate"><span class="pre">Point</span></code> Objects. This represents the nodes in the model. * <code class="docutils literal notranslate"><span class="pre">Frame</span></code> Objects. This represents the beams, columns and braces in the model. * <code class="docutils literal notranslate"><span class="pre">Area</span></code> Objects. This represents the floors and walls in the model.</p>
<section id="How-to-identify-objects-in-the-model?">
<h6 aria-level="7">How to identify objects in the model?<a class="headerlink" href="#How-to-identify-objects-in-the-model?" title="Permalink to this heading"></a></h6>
<p>Objects in a model are identified in two different ways: 1. Object <code class="docutils literal notranslate"><span class="pre">Unique</span> <span class="pre">Name</span></code>: Every object has a name within the model, unique for each object type (point, frame, area or link).</p>
<ol class="arabic simple" start="2">
<li><p>Object <code class="docutils literal notranslate"><span class="pre">Label</span></code>: Every object is identified by its location in plan, and this is called the label. Objects in different stories that have the same location in plan usually have the same label. To identify an object by its label, it is necessary to specify its label and story.</p></li>
</ol>
</section>
</section>
<section id="Adding-objects-to-a-group-by-its-Unique-Name">
<h6>Adding objects to a group by its Unique Name<a class="headerlink" href="#Adding-objects-to-a-group-by-its-Unique-Name" title="Permalink to this heading"></a></h6>
<p>To add an object to a group by its unique name, it is necessary to identify the object by its unique name and object type.</p>
<center><p><img alt="Object Unique Name" class="no-scaled-link" src="notebooks/....imagestutorialsObject_Unique_name.png" style="width: 600px;" /></p>
</center><section id="Add-a-single-object-to-a-group">
<h6 aria-level="7">Add a single object to a group<a class="headerlink" href="#Add-a-single-object-to-a-group" title="Permalink to this heading"></a></h6>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_object_from_name(unique_name,</span> <span class="pre">object_type,</span> <span class="pre">group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add a single object to the specified group.</p>
<p>Arguments: * unique_name – Object unique name in string format * object_type – Object type in string format. Valid values are: * frame * area * joint * link * group_name – Name of the group to be modified</p>
<p>Keyword Arguments: * replace_group – Optional. If True, the specified objects will replace the group. Otherwise, objects will be added to the group (default: {False}) * remove – Optional. If True, objects will be removed from specified group (default: {False})</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[4]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Identify the object by its unique name and object type</span>
<span class="n">NAME</span> <span class="o">=</span> <span class="s1">&#39;222&#39;</span>
<span class="n">TYPE</span> <span class="o">=</span> <span class="s1">&#39;frame&#39;</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;PyCSI Group&#39;</span>

<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_object_from_name</span><span class="p">(</span><span class="n">NAME</span><span class="p">,</span> <span class="n">TYPE</span><span class="p">,</span> <span class="n">GROUP</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">TYPE</span><span class="si">}</span><span class="s1"> object </span><span class="si">{</span><span class="n">NAME</span><span class="si">}</span><span class="s1"> added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
frame object 222 added to group: PyCSI Group
</pre></div></div>
</div>
</section>
<section id="Add-multiple-objects-to-a-group">
<h6 aria-level="7">Add multiple objects to a group<a class="headerlink" href="#Add-multiple-objects-to-a-group" title="Permalink to this heading"></a></h6>
<p>To add multiple objects to a group in a single call the objects must be passed to <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> with one of the following methods:</p>
</section>
<section id="Objects-in-a-Pandas-DataFrame">
<h6 aria-level="7">Objects in a Pandas DataFrame<a class="headerlink" href="#Objects-in-a-Pandas-DataFrame" title="Permalink to this heading"></a></h6>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_from_dataframe_names(objects,</span> <span class="pre">group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add multiple objects to a group.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">objects</span></code> argument must be a two-column DataFrame, where each row must contain the object’s unique name and object type.</p>
<p>See <a class="reference internal" href="#Add-a-single-object-to-a-group"><span class="std std-ref">above</span></a> for the full argument list</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[5]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Adding multiple objects from a pandas DataFrame</span>

<span class="c1"># See Tables tutorial for details of the next function</span>
<span class="n">frame_assignments</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="s1">&#39;Frame Assignments - Summary&#39;</span><span class="p">)</span>

<span class="c1"># Take the Unique Name column from Frame Assignments table and add a second column with the object type</span>
<span class="n">frame_unique_names</span> <span class="o">=</span> <span class="n">frame_assignments</span><span class="p">[</span><span class="s1">&#39;UniqueName&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">to_frame</span><span class="p">()</span>
<span class="n">frame_unique_names</span><span class="p">[</span><span class="s1">&#39;Type&#39;</span><span class="p">]</span> <span class="o">=</span> <span class="s1">&#39;frame&#39;</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Adding the following elements to group&#39;</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">frame_unique_names</span><span class="p">)</span>

<span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Frames from Names&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_from_dataframe_names</span><span class="p">(</span><span class="n">frame_unique_names</span><span class="p">,</span> <span class="n">GROUP</span><span class="p">,</span> <span class="n">replace_group</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Objects from DataFrame added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Adding the following elements to group
</pre></div></div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>UniqueName</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>81</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>1</th>
      <td>82</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>2</th>
      <td>83</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>3</th>
      <td>84</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>4</th>
      <td>85</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>343</th>
      <td>76</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>344</th>
      <td>77</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>345</th>
      <td>78</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>346</th>
      <td>79</td>
      <td>frame</td>
    </tr>
    <tr>
      <th>347</th>
      <td>80</td>
      <td>frame</td>
    </tr>
  </tbody>
</table>
<p>348 rows × 2 columns</p>
</div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Objects from DataFrame added to group: Frames from Names
</pre></div></div>
</div>
<p>Additionally, if all the objects you are adding to the group are of the same type, you can use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_of_same_type_from_dataframe_names(objects,</span> <span class="pre">group_name,</span> <span class="pre">object_type[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code>.</p>
<p>Here, the <code class="docutils literal notranslate"><span class="pre">objects</span></code> argument is a single-column DataFrame containing only the object’s unique name and the <code class="docutils literal notranslate"><span class="pre">object_type</span></code> argument must be one of the valid object types.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[6]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Adding multiple objects of the same type from a pandas DataFrame</span>

<span class="c1"># See Tables tutorial for details of the next function</span>
<span class="n">area_assignments</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="s1">&#39;Area Assignments - Summary&#39;</span><span class="p">)</span>

<span class="c1"># Take the Unique Name column from Area Assignments table</span>
<span class="n">area_assignments</span> <span class="o">=</span> <span class="n">area_assignments</span><span class="p">[</span><span class="s1">&#39;UniqueName&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">to_frame</span><span class="p">()</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Adding the following elements to group&#39;</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">area_assignments</span><span class="p">)</span>

<span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Areas from Names&#39;</span>
<span class="n">TYPE</span> <span class="o">=</span> <span class="s1">&#39;area&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_of_same_type_from_dataframe_names</span><span class="p">(</span><span class="n">area_assignments</span><span class="p">,</span> <span class="n">GROUP</span><span class="p">,</span> <span class="n">object_type</span><span class="o">=</span><span class="n">TYPE</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">TYPE</span><span class="si">}</span><span class="s1"> objects from DataFrame added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Adding the following elements to group
</pre></div></div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>UniqueName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
    </tr>
  </tbody>
</table>
</div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
area objects from DataFrame added to group: Areas from Names
</pre></div></div>
</div>
</section>
<section id="Objects-in-the-Clipboard">
<h6 aria-level="7">Objects in the Clipboard<a class="headerlink" href="#Objects-in-the-Clipboard" title="Permalink to this heading"></a></h6>
<p><em>Before using these methods you need to copy into your clipboard the list of objects to add to the group. You can grab this list from a text or excel file. See the</em><a class="reference external" href="resources">resources</a><em>folder for example of file contents.</em></p>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_from_clipboard_names(group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add multiple objects to a group. Open the <a class="reference external" href="..resourcesdataobjects_unique_names.txt">objects_unique_names.txt</a> or <a class="reference external" href="..resourcesdataobjects_unique_names.xlsx">objects_unique_names.xlsx</a> file and copy its content before running the following cell.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[7]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Objects from Clipboard Names&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_from_clipboard_names</span><span class="p">(</span><span class="n">GROUP</span><span class="p">,</span> <span class="n">wait_for_user</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Objects from Clipboard added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Adding to objects to Objects from Clipboard Names
Copy into your clipboard the objects to add
Objects from Clipboard added to group: Objects from Clipboard Names
</pre></div></div>
</div>
<p>Additionally, if all the objects you are adding to the group are of the same type, you can use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_of_same_type_from_clipboard_names(group_name,</span> <span class="pre">object_type[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code>.Open the <a class="reference external" href="..resourcesdataobjects_of_same_type_unique_names.txt">objects_of_same_type_unique_names.txt</a> or <a class="reference external" href="..resourcesdataobjects_unique_names.xlsx">objects_unique_names.xlsx</a> file and copy its content before running the following cell.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[8]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Points from Clipboard Names&#39;</span>
<span class="n">TYPE</span> <span class="o">=</span> <span class="s1">&#39;joint&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_of_same_type_from_clipboard_names</span><span class="p">(</span><span class="n">GROUP</span><span class="p">,</span> <span class="n">object_type</span><span class="o">=</span><span class="n">TYPE</span><span class="p">,</span> <span class="n">wait_for_user</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">TYPE</span><span class="si">}</span><span class="s1"> objects from Clipboard added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Adding to objects to Points from Clipboard Names
Copy into your clipboard the objects to add
joint objects from Clipboard added to group: Points from Clipboard Names
</pre></div></div>
</div>
</section>
</section>
<section id="Adding-objects-to-a-group-by-its-Label">
<h6>Adding objects to a group by its Label<a class="headerlink" href="#Adding-objects-to-a-group-by-its-Label" title="Permalink to this heading"></a></h6>
<p>To add an object to a group by its label, it is necessary to identify the object by its label and story.</p>
<center><p><img alt="Object Label" class="no-scaled-link" src="notebooks/....imagestutorialsObject_Label.png" style="width: 600px;" /></p>
</center><section id="id1">
<h6 aria-level="7">Add a single object to a group<a class="headerlink" href="#id1" title="Permalink to this heading"></a></h6>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_object_from_label(label,</span> <span class="pre">story,</span> <span class="pre">group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add a single object to the specified group.</p>
<p>Arguments: * label – Object label in string format * story – Object story in string format * group_name – Name of the group to be modified</p>
<p>Keyword Arguments: * replace_group – Optional. If True, the specified objects will replace the group. Otherwise, objects will be added to the group (default: {False}) * remove – Optional. If True, objects will be removed from specified group (default: {False})</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[9]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Identify the object by its unique name and object type</span>
<span class="n">LABEL</span> <span class="o">=</span> <span class="s1">&#39;B49&#39;</span>
<span class="n">STORY</span> <span class="o">=</span> <span class="s1">&#39;Roof&#39;</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;PyCSI Group&#39;</span>

<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_object_from_label</span><span class="p">(</span><span class="n">LABEL</span><span class="p">,</span> <span class="n">STORY</span><span class="p">,</span> <span class="n">GROUP</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;</span><span class="si">{</span><span class="n">LABEL</span><span class="si">}</span><span class="s1"> object </span><span class="si">{</span><span class="n">NAME</span><span class="si">}</span><span class="s1"> added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
B49 object 222 added to group: PyCSI Group
</pre></div></div>
</div>
</section>
<section id="id2">
<h6 aria-level="7">Add multiple objects to a group<a class="headerlink" href="#id2" title="Permalink to this heading"></a></h6>
<p>To add multiple objects to a group in a single call the objects must be passed to <code class="docutils literal notranslate"><span class="pre">PyCSI</span></code> with one of the following methods:</p>
</section>
<section id="id3">
<h6 aria-level="7">Objects in a Pandas DataFrame<a class="headerlink" href="#id3" title="Permalink to this heading"></a></h6>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_from_dataframe_labels(objects,</span> <span class="pre">group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add multiple objects to a group.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">objects</span></code> argument must be a two-column DataFrame, where each row must contain the object’s label and story.</p>
<p>See <a class="reference internal" href="#Adding-objects-to-a-group-by-its-Label"><span class="std std-ref">above</span></a> for the full argument list</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[10]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Adding multiple objects from a pandas DataFrame</span>

<span class="c1"># See Tables tutorial for details of the next function</span>
<span class="n">frame_assignments</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="s1">&#39;Frame Assignments - Summary&#39;</span><span class="p">)</span>


<span class="c1"># Take the Label and Story columns</span>
<span class="n">frame_labels</span> <span class="o">=</span> <span class="n">frame_assignments</span><span class="p">[[</span><span class="s1">&#39;Label&#39;</span><span class="p">,</span> <span class="s1">&#39;Story&#39;</span><span class="p">]]</span>
<span class="n">display</span><span class="p">(</span><span class="n">frame_labels</span><span class="p">)</span>

<span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Frames from Labels&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_from_dataframe_labels</span><span class="p">(</span><span class="n">frame_labels</span><span class="p">,</span> <span class="n">GROUP</span><span class="p">,</span> <span class="n">replace_group</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Objects from DataFrame added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Label</th>
      <th>Story</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>B1</td>
      <td>Roof</td>
    </tr>
    <tr>
      <th>1</th>
      <td>B2</td>
      <td>Roof</td>
    </tr>
    <tr>
      <th>2</th>
      <td>B3</td>
      <td>Roof</td>
    </tr>
    <tr>
      <th>3</th>
      <td>B4</td>
      <td>Roof</td>
    </tr>
    <tr>
      <th>4</th>
      <td>B5</td>
      <td>Roof</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>343</th>
      <td>C16</td>
      <td>Level 1</td>
    </tr>
    <tr>
      <th>344</th>
      <td>C17</td>
      <td>Level 1</td>
    </tr>
    <tr>
      <th>345</th>
      <td>C18</td>
      <td>Level 1</td>
    </tr>
    <tr>
      <th>346</th>
      <td>C19</td>
      <td>Level 1</td>
    </tr>
    <tr>
      <th>347</th>
      <td>C20</td>
      <td>Level 1</td>
    </tr>
  </tbody>
</table>
<p>348 rows × 2 columns</p>
</div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Objects from DataFrame added to group: Frames from Labels
</pre></div></div>
</div>
</section>
<section id="id4">
<h6 aria-level="7">Objects in the Clipboard<a class="headerlink" href="#id4" title="Permalink to this heading"></a></h6>
<p><em>Before using these methods you need to copy into your clipboard the list of objects to add to the group. You can grab this list from a text or excel file. See the</em><a class="reference external" href="resources">resources</a><em>folder for example of file contents.</em></p>
<p>Use the <code class="docutils literal notranslate"><span class="pre">.groups.add_objects_from_clipboard_labels(group_name[,</span> <span class="pre">replace_group,</span> <span class="pre">remove])</span></code> method to add multiple objects to a group. Open the <a class="reference external" href="..resourcesdataobjects_labels.txt">objects_labels.txt</a> or <a class="reference external" href="..resourcesdataobjects_labels.xlsx">objects_labels.xlsx</a> file and copy its content before running the following cell.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[11]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Add objects to Group</span>
<span class="n">GROUP</span> <span class="o">=</span> <span class="s1">&#39;Objects from Clipboard Labels&#39;</span>
<span class="n">model</span><span class="o">.</span><span class="n">groups</span><span class="o">.</span><span class="n">add_objects_from_clipboard_labels</span><span class="p">(</span><span class="n">GROUP</span><span class="p">,</span> <span class="n">wait_for_user</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Objects from Clipboard added to group: </span><span class="si">{</span><span class="n">GROUP</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Adding to objects to Objects from Clipboard Labels
Copy into your clipboard the objects to add
Objects from Clipboard added to group: Objects from Clipboard Labels
</pre></div></div>
</div>
</section>
</section>
</section>
</section>
<section id="Next--&gt;-Example-Use">
<h4>Next -&gt; <a class="reference internal" href="index.html#document-notebooks/5_Example_use"><span class="doc">Example Use</span></a><a class="headerlink" href="#Next-->-Example-Use" title="Permalink to this heading"></a></h4>
<p><strong>REMEMBER to shut down the Kernel before leaving</strong></p>
<p>Click <code class="docutils literal notranslate"><span class="pre">Kernel</span> <span class="pre">-&gt;</span> <span class="pre">Shut</span> <span class="pre">Down</span> <span class="pre">Kernel</span></code></p>
<section id="Contact">
<h5>Contact<a class="headerlink" href="#Contact" title="Permalink to this heading"></a></h5>
<p>For questions or comments please reach out to:</p>
<ul class="simple">
<li><p>Luis Pancardo: <a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Daniel Gaspar: <a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>
</section>
<span id="document-notebooks/5_Example_use"></span><section id="5.-PyCSI-Example-Use">
<h3>5. PyCSI Example Use<a class="headerlink" href="#5.-PyCSI-Example-Use" title="Permalink to this heading"></a></h3>
<p>The following example shows how to use PyCSI to get data from a model and create a plot.</p>
<section id="Statement">
<h4>Statement<a class="headerlink" href="#Statement" title="Permalink to this heading"></a></h4>
<p>The models in the <a class="reference external" href="../resources/example_model/5_Example_use_models">5_Example_use_models</a> folder represent the different model updates in the Design Development phase of a building. The following is a summary of the modelling process:</p>
<ol class="arabic simple">
<li><p><strong>Model 1</strong></p></li>
</ol>
<ul class="simple">
<li><p>Modeled SFRS framing, gravity framing and concrete over metal deck elements.</p></li>
<li><p>Model considers only the distributed mass over the slab area</p></li>
</ul>
<ol class="arabic simple" start="2">
<li><p><strong>Model 2</strong></p></li>
</ol>
<ul class="simple">
<li><p>Added mass at the perimeter framing to represent the self-weight of the exterior walls.</p></li>
</ul>
<ol class="arabic simple" start="3">
<li><p><strong>Model 3</strong></p></li>
</ol>
<ul class="simple">
<li><p>Per architectural updates, the mass of Level 3 and the Roof level got increased in order to consider heavy equipment located at this levels.</p></li>
<li><p>MEP slab openings included in the model</p></li>
</ul>
<ol class="arabic simple" start="4">
<li><p><strong>Model 4</strong></p></li>
</ol>
<ul class="simple">
<li><p>Building shape was updated to an L-shape.</p></li>
<li><p>Slab openings for stairs and elevator shafts included in the model</p></li>
</ul>
<p>The objective is to make a comparison of the Maximum Story Drifts at each step of the design process. To achieve this, PyCSI is used to open each model, get the drifts and plot the results.</p>
</section>
<section id="Example-Code">
<h4>Example Code<a class="headerlink" href="#Example-Code" title="Permalink to this heading"></a></h4>
<p>The following code achieves the objective set in the example statement.</p>
<section id="1.-Initial-Setup">
<h5>1. Initial Setup<a class="headerlink" href="#1.-Initial-Setup" title="Permalink to this heading"></a></h5>
<p>The following code imports the required packages, including PyCSI. Additionally, it creates the instance of the ETABS model class and creates a new window.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[1]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Package imports</span>

<span class="kn">import</span> <span class="nn">os</span>
<span class="kn">import</span> <span class="nn">math</span>

<span class="k">try</span><span class="p">:</span>
    <span class="c1"># PyCSI import</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>

<span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
    <span class="c1">###################################################################</span>
    <span class="c1"># The following lines are only necessary for these tutorials</span>
    <span class="kn">from</span> <span class="nn">pathlib</span> <span class="kn">import</span> <span class="n">Path</span>
    <span class="n">pyCSI_dir</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">Path</span><span class="p">(</span><span class="n">os</span><span class="o">.</span><span class="n">getcwd</span><span class="p">())</span><span class="o">.</span><span class="n">parents</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="n">os</span><span class="o">.</span><span class="n">chdir</span><span class="p">(</span><span class="n">pyCSI_dir</span><span class="p">)</span>
    <span class="kn">import</span> <span class="nn">pyCSI</span>
    <span class="c1">###################################################################</span>

<span class="kn">from</span> <span class="nn">IPython.display</span> <span class="kn">import</span> <span class="n">Image</span>
<span class="kn">import</span> <span class="nn">matplotlib.pyplot</span> <span class="k">as</span> <span class="nn">plt</span>
<span class="kn">import</span> <span class="nn">pandas</span> <span class="k">as</span> <span class="nn">pd</span>

<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">ETABSModel</span> <span class="c1"># PyCSI ETABS model class</span>
<span class="kn">from</span> <span class="nn">pyCSI</span> <span class="kn">import</span> <span class="n">LengthUnit</span> <span class="c1"># PyCSI Length unit enumerator</span>

<span class="n">model</span> <span class="o">=</span> <span class="n">ETABSModel</span><span class="p">(</span><span class="n">version</span><span class="o">=</span><span class="mi">19</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">get_model</span><span class="p">(</span><span class="n">active_model</span><span class="o">=</span><span class="kc">False</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>

####################################################################
DEGENKOLB ENGINEERS
You are using PyCSI v0.1
Questions or comments contact Luis Pancardo
####################################################################

</pre></div></div>
</div>
</section>
<section id="2.-Get-the-model-names">
<h5>2. Get the model names<a class="headerlink" href="#2.-Get-the-model-names" title="Permalink to this heading"></a></h5>
<p>To open all of the available models using PyCSI, the following cell gets a list of all the models inside the from the <a class="reference external" href="../resources/example_model/5_Example_use_models">5_Example_use_models</a> folder.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[2]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Example model location</span>
<span class="n">models_path</span> <span class="o">=</span> <span class="n">pyCSI_dir</span> <span class="o">+</span> <span class="s1">&#39;/docs/tutorials/resources/example_model/5_Example_use_models&#39;</span>

<span class="c1"># Get a list of all the files in the folder</span>
<span class="n">files</span> <span class="o">=</span> <span class="n">os</span><span class="o">.</span><span class="n">listdir</span><span class="p">(</span><span class="n">models_path</span><span class="p">)</span>

<span class="c1"># Create a list with all the files that end with *.EDB (ETABS files)</span>
<span class="n">model_files</span> <span class="o">=</span> <span class="p">[</span><span class="n">models_path</span> <span class="o">+</span> <span class="s1">&#39;/&#39;</span> <span class="o">+</span> <span class="n">file</span> <span class="k">for</span> <span class="n">file</span> <span class="ow">in</span> <span class="n">files</span> <span class="k">if</span> <span class="n">file</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;.EDB&quot;</span><span class="p">)]</span>
<span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Found </span><span class="si">{</span><span class="nb">len</span><span class="p">(</span><span class="n">model_files</span><span class="p">)</span><span class="si">}</span><span class="s1"> ETABS model&#39;</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">model_files</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Found 4 ETABS model
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
[&#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI/docs/tutorials/resources/example_model/5_Example_use_models/model_1.EDB&#39;,
 &#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI/docs/tutorials/resources/example_model/5_Example_use_models/model_2.EDB&#39;,
 &#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI/docs/tutorials/resources/example_model/5_Example_use_models/model_3.EDB&#39;,
 &#39;c:\\Users\\lpancardo\\OneDrive - Degenkolb Engineers\\Documents\\Projects\\Local Working\\12. Coders Group\\PyCSI/docs/tutorials/resources/example_model/5_Example_use_models/model_4.EDB&#39;]
</pre></div></div>
</div>
</section>
<section id="3.-Initialize-the-plot">
<h5>3. Initialize the plot<a class="headerlink" href="#3.-Initialize-the-plot" title="Permalink to this heading"></a></h5>
<p>In this example we are using matplotlib to created the maximum drift plots. For reference of matplotlib methods and properties se their <a class="reference external" href="https://matplotlib.org/stable/api/matplotlib_configuration_api.html">documentation</a></p>
<p>The following code will create the plot figure. It starts as an empty plot and data will be added for each model.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[3]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Initialize plot figure</span>
<span class="n">plt</span><span class="o">.</span><span class="n">figure</span><span class="p">(</span><span class="n">figsize</span><span class="o">=</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="mi">6</span><span class="p">))</span>
<span class="n">drift_plot</span> <span class="o">=</span> <span class="n">plt</span><span class="o">.</span><span class="n">gcf</span><span class="p">()</span>

<span class="c1"># Create 2 subplots, one for each analysis direction</span>
<span class="n">x_plot</span> <span class="o">=</span> <span class="n">plt</span><span class="o">.</span><span class="n">subplot</span><span class="p">(</span><span class="mi">121</span><span class="p">)</span>
<span class="n">y_plot</span> <span class="o">=</span> <span class="n">plt</span><span class="o">.</span><span class="n">subplot</span><span class="p">(</span><span class="mi">122</span><span class="p">)</span>

<span class="c1"># Make a list with the plots in each direction</span>
<span class="n">plots</span> <span class="o">=</span> <span class="p">[</span><span class="n">x_plot</span><span class="p">,</span> <span class="n">y_plot</span><span class="p">]</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<img alt="_images/notebooks_5_Example_use_12_0.png" src="_images/notebooks_5_Example_use_12_0.png" />
</div>
</div>
</section>
<section id="4.-Open-the-ETABS-models-and-get-the-required-data">
<h5>4. Open the ETABS models and get the required data<a class="headerlink" href="#4.-Open-the-ETABS-models-and-get-the-required-data" title="Permalink to this heading"></a></h5>
<p>PyCSI is used to open each of the models found in the example folder. For each model the following is done:</p>
<ol class="arabic simple" start="2">
<li><p>Open the existing file in the created window.</p></li>
<li><p>Make sure the model is unlocked to make changes.</p></li>
<li><p>Set the display length units to feet.</p></li>
<li><p>Set the load cases “DXE-Drift” and “DYE-Drift” as the only load cases to run.</p></li>
<li><p>Run the analysis.</p></li>
<li><p>Get story elevations from story definitions table</p></li>
<li><p>For each load case ‘DXE-Drift’ and ‘DYE-Drift’:</p>
<ol class="arabic simple">
<li><p>Set tables property to only return data for corresponding load case.</p></li>
<li><p>Get drifts from story drifts table.</p></li>
<li><p>Plot data into corresponding plot</p></li>
</ol>
</li>
<li><p>Unlock the model to delete analysis results</p></li>
</ol>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[4]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Function definition to calculate the story elevations</span>
<span class="k">def</span> <span class="nf">reverse_cumsum</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">pd</span><span class="o">.</span><span class="n">Series</span><span class="p">)</span> <span class="o">-&gt;</span> <span class="n">pd</span><span class="o">.</span><span class="n">Series</span><span class="p">:</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;Returns a DataFrame containing the cumulative sum of a</span>
<span class="sd">    specified column in reverse order&#39;&#39;&#39;</span>

    <span class="n">cumulative_sum</span> <span class="o">=</span> <span class="n">data</span><span class="o">.</span><span class="n">iloc</span><span class="p">[::</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">.</span><span class="n">cumsum</span><span class="p">()</span>
    <span class="k">return</span> <span class="n">cumulative_sum</span><span class="p">[::</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span>

<span class="c1"># Change visible property to false to hide the window</span>
<span class="n">model</span><span class="o">.</span><span class="n">visible</span> <span class="o">=</span> <span class="kc">True</span>

<span class="c1"># Load cases of interest</span>
<span class="n">load_cases</span> <span class="o">=</span> <span class="p">[</span><span class="s1">&#39;DXE-Drift&#39;</span><span class="p">,</span> <span class="s1">&#39;DYE-Drift&#39;</span><span class="p">]</span>

<span class="c1"># Direction of analysis</span>
<span class="n">directions</span> <span class="o">=</span> <span class="p">[</span><span class="s1">&#39;X&#39;</span><span class="p">,</span> <span class="s1">&#39;Y&#39;</span><span class="p">]</span>

<span class="c1"># Store maximum drift for later use</span>
<span class="n">max_drift</span> <span class="o">=</span> <span class="mi">0</span>

<span class="c1"># Loop through the models</span>
<span class="k">for</span> <span class="n">i</span><span class="p">,</span> <span class="n">file</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="n">model_files</span><span class="p">):</span>

    <span class="c1"># Open the model</span>
    <span class="n">model</span><span class="o">.</span><span class="n">file</span><span class="o">.</span><span class="n">open_file</span><span class="p">(</span><span class="n">file</span><span class="p">)</span>

    <span class="c1"># Make sure the model is unlocked to make changes.</span>
    <span class="n">model</span><span class="o">.</span><span class="n">lock</span> <span class="o">=</span> <span class="kc">False</span>

    <span class="c1"># Set force units to KIPS</span>
    <span class="n">model</span><span class="o">.</span><span class="n">length_unit</span> <span class="o">=</span> <span class="n">LengthUnit</span><span class="o">.</span><span class="n">FT</span>

    <span class="c1"># Set DX and DY to run</span>
    <span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">set_load_cases_to_run</span><span class="p">(</span><span class="kc">False</span><span class="p">)</span> <span class="c1"># Set all load cases to Do not Run</span>
    <span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">set_load_cases_to_run</span><span class="p">(</span><span class="kc">True</span><span class="p">,</span> <span class="n">load_cases</span><span class="p">)</span>

    <span class="c1"># Run analysis</span>
    <span class="n">model</span><span class="o">.</span><span class="n">analysis</span><span class="o">.</span><span class="n">run_analysis</span><span class="p">()</span>

    <span class="c1"># Get story elevations</span>
    <span class="n">story_definitions</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="s1">&#39;Story Definitions&#39;</span><span class="p">)</span>

    <span class="c1"># Reverse cumulative sum of the Height column to calculate the story elevations.</span>
    <span class="n">story_definitions</span><span class="p">[</span><span class="s1">&#39;Elevation&#39;</span><span class="p">]</span> <span class="o">=</span> <span class="n">reverse_cumsum</span><span class="p">(</span><span class="n">story_definitions</span><span class="p">[</span><span class="s1">&#39;Height&#39;</span><span class="p">])</span>

    <span class="c1"># Add the value zero for the elevation of the base</span>
    <span class="n">story_elevations</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">concat</span><span class="p">([</span><span class="n">story_definitions</span><span class="p">[</span><span class="s1">&#39;Elevation&#39;</span><span class="p">],</span> <span class="n">pd</span><span class="o">.</span><span class="n">Series</span><span class="p">([</span><span class="mi">0</span><span class="p">])])</span>

    <span class="c1"># Return no data from load combinations</span>
    <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_combos</span> <span class="o">=</span> <span class="kc">None</span>

    <span class="k">for</span> <span class="n">load_case</span><span class="p">,</span> <span class="n">direction</span><span class="p">,</span> <span class="n">plot</span> <span class="ow">in</span> <span class="nb">zip</span><span class="p">(</span><span class="n">load_cases</span><span class="p">,</span> <span class="n">directions</span><span class="p">,</span> <span class="n">plots</span><span class="p">):</span>

        <span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Getting data for </span><span class="si">{</span><span class="n">direction</span><span class="si">}</span><span class="s1"> Direction&#39;</span><span class="p">)</span>

        <span class="c1"># To avoid manually filtering for each load case,</span>
        <span class="c1"># specify to only get results for the corresponding load case</span>
        <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">load_cases</span> <span class="o">=</span> <span class="p">[</span><span class="n">load_case</span><span class="p">]</span>

        <span class="c1"># Get story drifts data</span>
        <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Getting drifts table&#39;</span><span class="p">)</span>
        <span class="n">drifts_table</span> <span class="o">=</span> <span class="n">model</span><span class="o">.</span><span class="n">tables</span><span class="o">.</span><span class="n">get_table_dataframe</span><span class="p">(</span><span class="s1">&#39;Story Drifts&#39;</span><span class="p">)</span>

        <span class="c1"># Filter table for drifts only in the direction of analysis</span>
        <span class="n">drifts_table</span> <span class="o">=</span> <span class="n">drifts_table</span><span class="p">[</span><span class="n">drifts_table</span><span class="p">[</span><span class="s1">&#39;Direction&#39;</span><span class="p">]</span> <span class="o">==</span> <span class="n">direction</span><span class="p">]</span>

        <span class="c1"># Take the Drift column and add the value zero for the drift at the base</span>
        <span class="n">drifts</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">concat</span><span class="p">([</span><span class="n">drifts_table</span><span class="p">[</span><span class="s1">&#39;Drift&#39;</span><span class="p">],</span> <span class="n">pd</span><span class="o">.</span><span class="n">Series</span><span class="p">([</span><span class="mi">0</span><span class="p">])])</span>

        <span class="c1"># Get maximum drift</span>
        <span class="n">max_drift</span> <span class="o">=</span> <span class="nb">max</span><span class="p">(</span><span class="n">drifts</span><span class="o">.</span><span class="n">max</span><span class="p">(),</span> <span class="n">max_drift</span><span class="p">)</span>

        <span class="c1"># Plot the data in corresponding plot</span>
        <span class="n">label</span> <span class="o">=</span> <span class="sa">f</span><span class="s1">&#39;Model </span><span class="si">{</span><span class="n">i</span><span class="o">+</span><span class="mi">1</span><span class="si">}</span><span class="s1"> - </span><span class="si">{</span><span class="n">direction</span><span class="si">}</span><span class="s1"> Drift&#39;</span>
        <span class="n">plot</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="n">drifts</span><span class="p">,</span> <span class="n">story_elevations</span><span class="p">,</span> <span class="n">label</span><span class="o">=</span><span class="n">label</span><span class="p">)</span>
        <span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Data added to plot&#39;</span><span class="p">)</span>

    <span class="c1"># Unlock model to delete analysis results</span>
    <span class="n">model</span><span class="o">.</span><span class="n">lock</span> <span class="o">=</span> <span class="kc">False</span>
    <span class="nb">print</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Finished with model </span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">get_file_name</span><span class="p">()</span><span class="si">}</span><span class="s1">&#39;</span><span class="p">,</span> <span class="n">end</span><span class="o">=</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Successfully connected to model_1.EDB
Running analysis...
Analysis finished!
Getting data for X Direction
Getting drifts table
Data added to plot
Getting data for Y Direction
Getting drifts table
Data added to plot
Finished with model model_1.EDB

Successfully connected to model_2.EDB
Running analysis...
Analysis finished!
Getting data for X Direction
Getting drifts table
Data added to plot
Getting data for Y Direction
Getting drifts table
Data added to plot
Finished with model model_2.EDB

Successfully connected to model_3.EDB
Running analysis...
Analysis finished!
Getting data for X Direction
Getting drifts table
Data added to plot
Getting data for Y Direction
Getting drifts table
Data added to plot
Finished with model model_3.EDB

Successfully connected to model_4.EDB
Running analysis...
Analysis finished!
Getting data for X Direction
Getting drifts table
Data added to plot
Getting data for Y Direction
Getting drifts table
Data added to plot
Finished with model model_4.EDB

</pre></div></div>
</div>
</section>
<section id="5.-Available-Data">
<h5>5. Available Data<a class="headerlink" href="#5.-Available-Data" title="Permalink to this heading"></a></h5>
<p>The following is a sample of the data from the last analyzed model</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[5]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Story Definitions</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Story Definitions Table&#39;</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">story_definitions</span><span class="p">)</span>

<span class="c1"># Story Drifts</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\n\n</span><span class="s1">Story Drifts Table&#39;</span><span class="p">)</span>
<span class="n">display</span><span class="p">(</span><span class="n">drifts_table</span><span class="p">)</span>
<br/></pre></div>
</div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Story Definitions Table
</pre></div></div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Tower</th>
      <th>Story</th>
      <th>Height</th>
      <th>IsMaster</th>
      <th>SimilarTo</th>
      <th>IsSpliced</th>
      <th>Color</th>
      <th>GUID</th>
      <th>Elevation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>T1</td>
      <td>Roof</td>
      <td>17</td>
      <td>Yes</td>
      <td>None</td>
      <td>No</td>
      <td>Magenta</td>
      <td>c905fc00-3ae9-4589-84ca-6529ed1b09bd</td>
      <td>66</td>
    </tr>
    <tr>
      <th>1</th>
      <td>T1</td>
      <td>Level 3</td>
      <td>17</td>
      <td>Yes</td>
      <td>None</td>
      <td>No</td>
      <td>Yellow</td>
      <td>e2d076eb-9522-4ede-aa35-1e6ed9554c60</td>
      <td>49</td>
    </tr>
    <tr>
      <th>2</th>
      <td>T1</td>
      <td>Level 2</td>
      <td>17</td>
      <td>No</td>
      <td>Level 3</td>
      <td>No</td>
      <td>Gray8Dark</td>
      <td>001e8d87-6602-4045-b7df-5141eefa96d4</td>
      <td>32</td>
    </tr>
    <tr>
      <th>3</th>
      <td>T1</td>
      <td>Level 1</td>
      <td>15</td>
      <td>No</td>
      <td>Level 3</td>
      <td>No</td>
      <td>Blue</td>
      <td>95581b41-4c60-498d-b1ea-e56b05a3ee73</td>
      <td>15</td>
    </tr>
  </tbody>
</table>
</div></div>
</div>
<div class="nboutput docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>


Story Drifts Table
</pre></div></div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area rendered_html docutils container">
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Story</th>
      <th>OutputCase</th>
      <th>CaseType</th>
      <th>StepType</th>
      <th>Direction</th>
      <th>Drift</th>
      <th>Label</th>
      <th>X</th>
      <th>Y</th>
      <th>Z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>Roof</td>
      <td>DYE-Drift</td>
      <td>LinRespSpec</td>
      <td>Max</td>
      <td>Y</td>
      <td>0.009275</td>
      <td>69</td>
      <td>-0.5</td>
      <td>90.5</td>
      <td>66</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Level 3</td>
      <td>DYE-Drift</td>
      <td>LinRespSpec</td>
      <td>Max</td>
      <td>Y</td>
      <td>0.012301</td>
      <td>69</td>
      <td>-0.5</td>
      <td>90.5</td>
      <td>49</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Level 2</td>
      <td>DYE-Drift</td>
      <td>LinRespSpec</td>
      <td>Max</td>
      <td>Y</td>
      <td>0.015760</td>
      <td>69</td>
      <td>-0.5</td>
      <td>90.5</td>
      <td>32</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Level 1</td>
      <td>DYE-Drift</td>
      <td>LinRespSpec</td>
      <td>Max</td>
      <td>Y</td>
      <td>0.019700</td>
      <td>4</td>
      <td>0.0</td>
      <td>90.0</td>
      <td>15</td>
    </tr>
  </tbody>
</table>
</div></div>
</div>
</section>
<section id="5.-Customize-plots">
<h5>5. Customize plots<a class="headerlink" href="#5.-Customize-plots" title="Permalink to this heading"></a></h5>
<p>Define titles and labels for each plot. Finally save the plot to an image.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[6]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Set figure title</span>
<span class="n">drift_plot</span><span class="o">.</span><span class="n">suptitle</span><span class="p">(</span><span class="s1">&#39;Maximum Story Drifts&#39;</span><span class="p">)</span>

<span class="c1"># Set title and labels for each plot</span>
<span class="k">for</span> <span class="n">direction</span><span class="p">,</span> <span class="n">plot</span> <span class="ow">in</span> <span class="nb">zip</span><span class="p">(</span><span class="n">directions</span><span class="p">,</span> <span class="n">plots</span><span class="p">):</span>
    <span class="c1"># Set title for each plot</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">set_title</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Story Drifts in </span><span class="si">{</span><span class="n">direction</span><span class="si">}</span><span class="s1"> Direction&#39;</span><span class="p">)</span>

    <span class="c1"># Set X axis labels</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">set_xlabel</span><span class="p">(</span><span class="s1">&#39;Drift&#39;</span><span class="p">)</span>

    <span class="c1"># Set X axis limits</span>
    <span class="n">xmin</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="n">xmax</span> <span class="o">=</span> <span class="n">math</span><span class="o">.</span><span class="n">ceil</span><span class="p">(</span><span class="n">max_drift</span><span class="o">*</span><span class="mi">100</span><span class="p">)</span><span class="o">/</span><span class="mi">100</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">set_xlim</span><span class="p">(</span><span class="n">xmin</span><span class="p">,</span> <span class="n">max_drift</span><span class="p">)</span>

    <span class="c1"># Set Y axis label</span>
    <span class="c1"># Use .length_unit to display the elevation units</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">set_ylabel</span><span class="p">(</span><span class="sa">f</span><span class="s1">&#39;Elevation [</span><span class="si">{</span><span class="n">model</span><span class="o">.</span><span class="n">length_unit</span><span class="si">}</span><span class="s1">]&#39;</span><span class="p">)</span>

    <span class="c1"># Set X axis limits</span>
    <span class="n">ymin</span> <span class="o">=</span> <span class="n">story_elevations</span><span class="o">.</span><span class="n">min</span><span class="p">()</span>
    <span class="n">ymax</span> <span class="o">=</span> <span class="n">math</span><span class="o">.</span><span class="n">ceil</span><span class="p">(</span><span class="n">story_elevations</span><span class="o">.</span><span class="n">max</span><span class="p">()</span><span class="o">/</span><span class="mi">10</span><span class="p">)</span><span class="o">*</span><span class="mi">10</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">set_ylim</span><span class="p">(</span><span class="n">ymin</span><span class="p">,</span> <span class="n">ymax</span><span class="p">)</span>

    <span class="c1"># Show legend on each plot</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">legend</span><span class="p">()</span>

    <span class="c1"># Show grid</span>
    <span class="n">plot</span><span class="o">.</span><span class="n">grid</span><span class="p">(</span><span class="kc">True</span><span class="p">)</span>

<span class="c1"># Stretch plot to use all available space in figure</span>
<span class="n">drift_plot</span><span class="o">.</span><span class="n">tight_layout</span><span class="p">()</span>

<span class="c1"># Finally save the plot result</span>
<span class="n">image_path</span> <span class="o">=</span> <span class="s1">&#39;docs/images/tutorials/drift_plot.png&#39;</span>
<span class="n">drift_plot</span><span class="o">.</span><span class="n">savefig</span><span class="p">(</span><span class="n">image_path</span><span class="p">)</span>

<span class="c1"># Show final plot</span>
<span class="n">Image</span><span class="p">(</span><span class="n">image_path</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[6]:
</pre></div>
</div>
<div class="output_area docutils container">
<img alt="_images/notebooks_5_Example_use_18_0.png" src="_images/notebooks_5_Example_use_18_0.png" />
</div>
</div>
</section>
<section id="Close-the-model">
<h5>Close the model<a class="headerlink" href="#Close-the-model" title="Permalink to this heading"></a></h5>
<p>Finally, to close a model use the .<code class="docutils literal notranslate"><span class="pre">close_application([save_model])</span></code> method.</p>
<div class="nbinput docutils container">
<div class="prompt highlight-none notranslate"><div class="highlight"><pre><span></span>[7]:
</pre></div>
</div>
<div class="input_area highlight-ipython3 notranslate"><div class="highlight"><pre><span></span><span class="c1"># Set save_model to True to save before closing, default is True</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">&#39;Closing model&#39;</span><span class="p">)</span>
<span class="n">model</span><span class="o">.</span><span class="n">close_application</span><span class="p">(</span><span class="n">save_model</span><span class="o">=</span><span class="kc">False</span><span class="p">)</span>
</pre></div>
</div>
</div>
<div class="nboutput nblast docutils container">
<div class="prompt empty docutils container">
</div>
<div class="output_area docutils container">
<div class="highlight"><pre>
Closing model
</pre></div></div>
</div>
</section>
</section>
<section id="Next--&gt;-Troubleshooting-&amp;-FAQs">
<h4>Next -&gt; <a class="reference internal" href="index.html#document-notebooks/6_Troubleshooting_and_FAQs"><span class="doc">Troubleshooting &amp; FAQs</span></a><a class="headerlink" href="#Next-->-Troubleshooting-&-FAQs" title="Permalink to this heading"></a></h4>
<p><strong>REMEMBER to shut down the Kernel before leaving</strong></p>
<p>Click <code class="docutils literal notranslate"><span class="pre">Kernel</span> <span class="pre">-&gt;</span> <span class="pre">Shut</span> <span class="pre">Down</span> <span class="pre">Kernel</span></code></p>
<section id="Contact">
<h5>Contact<a class="headerlink" href="#Contact" title="Permalink to this heading"></a></h5>
<p>For questions or comments please reach out to:</p>
<ul class="simple">
<li><p>Luis Pancardo: <a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Daniel Gaspar: <a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>
</section>
<span id="document-notebooks/6_Troubleshooting_and_FAQs"></span><section id="6.-Troubleshooting-and-FAQs">
<h3>6. Troubleshooting and FAQs<a class="headerlink" href="#6.-Troubleshooting-and-FAQs" title="Permalink to this heading"></a></h3>
</section>
</div>
</section>
<section id="updates">
<h2>Updates<a class="headerlink" href="#updates" title="Permalink to this heading"></a></h2>
<p>Major updates: - (2024.03.25): First uploaded version.</p>
</section>
<section id="contact">
<h2>Contact<a class="headerlink" href="#contact" title="Permalink to this heading"></a></h2>
<ul class="simple">
<li><p>Lead Developer: <strong>Luis Pancardo</strong> -
<a class="reference external" href="mailto:lpancardo&#37;&#52;&#48;degenkolb&#46;com">lpancardo<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
<li><p>Developer: <strong>Daniel Gaspar</strong> -
<a class="reference external" href="mailto:dgaspar&#37;&#52;&#48;degenkolb&#46;com">dgaspar<span>&#64;</span>degenkolb<span>&#46;</span>com</a></p></li>
</ul>
</section>
</section>


           </div>
          </div>
          <footer>

  <hr/>

  <div role="contentinfo">
    <p>&#169; Copyright 2024, Degenkolb Engineers.
      <span class="commit">Revision <code>effbf2a3</code>.
      </span></p>
  </div>

  Built with <a href="https://www.sphinx-doc.org/">Sphinx</a> using a
    <a href="https://github.com/readthedocs/sphinx_rtd_theme">theme</a>
    provided by <a href="https://readthedocs.org">Read the Docs</a>.
   

</footer>
        </div>
      </div>
    </section>
  </div>
  

  <div class="rst-versions" data-toggle="rst-versions" role="note" aria-label="Versions">
    <span class="rst-current-version" data-toggle="rst-current-version">
      <span class="fa fa-book"> Read the Docs</span>
      v: latest
      <span class="fa fa-caret-down"></span>
    </span>
    <div class="rst-other-versions">
      <dl>
        <dt>Versions</dt>
        
          <dd><a href="/en/latest/">latest</a></dd>
        
      </dl>
      <dl>
        <dt>Downloads</dt>
        
      </dl>
      <dl>
        
        <dt>On Read the Docs</dt>
          <dd>
            <a href="//readthedocs.org/projects/pycsi-trial-documentation-v4/?fromdocs=pycsi-trial-documentation-v4">Project Home</a>
          </dd>
          <dd>
            <a href="//readthedocs.org/builds/pycsi-trial-documentation-v4/?fromdocs=pycsi-trial-documentation-v4">Builds</a>
          </dd>
      </dl>
    </div>
  </div>
<script>
      jQuery(function () {
          SphinxRtdTheme.Navigation.enable(true);
      });
  </script> 

</body>
</html>