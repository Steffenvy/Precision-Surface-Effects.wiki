<!-- WIKIDOC CONFIG
--filename ../jTDC/documentation/jtdc-documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 9
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
<head>
<STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%;}	
	table { border: 1px solid #ccc; }

	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	tr.topborder td { border-top: 1px solid #ccc; }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	table.datafifo td, table.combinedtime td { border:1px solid grey; text-align: center;}
	table.datafifo td:first-child { text-align: left; }
	table.datafifo tr:first-child td { font-weight: bold; }

	table.combinedtime td { text-align: center;  width: auto !important; }

	.green {background-color: #73e600;}
	.yellow {background-color: yellow;}
	.breakbefore { page-break-before: always; }
	.breakafter { page-break-after: always; }
	.wiki_only { display: none; }

	img { padding: 5px; }
	img.bram_recorder { width:30%; padding: 10px; }
	img.simple_tdc { width:82%; }
	img.doublepage_TDC { width:82%; }
	img.TDL { width:70%; }
	img.jTDC { width:82%; }
	img.serializer { width:80%; padding: 20px 0 20px 0; }
	img.readout_inl { width:62%; padding: 0; }
	img.readout_dnl { width:62%; padding: 0; }
	img.lab { padding:0; }
</STYLE>
</head>
<body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
</body></html>
WIKIDOC HTMLFOOT -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>jTDC</b> Documentation<br><span class='generated'>generated from jTDC github wiki: ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of config section -->

<!-- WIKIDOC PDFONLY
<h1>Precision Surface Effects</h1>
WIKIDOC PDFONLY -->





You should look at the examples, especially about the CollisionSounds script. Because a lot of the default script values are arbitrary, but the proper values are assigned to the prefabs, depending on what sounds good, but that means that the values aren't magic numbers either, they're just the numbers that they were left at after solving the audio problems that came up.

### 

### There is one major thing you should keep in mind, the asset is designed to have the most control possible, which means there can be:
   
   Many variables, including many multipliers. You can and should ignore them unless you want to control them.
   
   Quite a complicated sampling system code-wise (But I've given some powerful scripts that do it for you). For example, this is the simplest way to play a sound:
```
var outputs = soundSet.data.GetRaycastSurfaceTypes(pos, dir);
outputs.Downshift(); //albeit this function doesn't affect the 1st output, so it's not necessary for this
soundSet.PlayOneShot(outputs[0], audioSource);
```
(For "pos" you can use `transform.position`. For dir you can use `-transform.up`, `Vector3.down`, or `Physics.gravity`)

And the reason it's so lengthy is because:
- There are many different things you could do with the information, so it is modular.
- I give the ability to get more than 1 output.
- DownShift is used to smoothly cull the list to the maxCount (default is 1) and using minimumWeight (default is 0). Until you do this, it is not guaranteed to be maxCount or fewer.

If you need more control than the (following) scripts, you should start getting comfortable knowing the parameters you have control over though. This is the equivalent of the last line (`soundSet.PlayOneShot(outputs[0], audioSource);`):

```
var output = outputs[0];
float volume = output.volume * output.weight;
soundSet.surfaceTypeSounds[output.surfaceTypeID].PlayOneShot(audioSource, volume, output.pitch);
```


### The aforementioned scripts/components are:
- **SurfaceEffectsBase** - This is a basic class you can inherit from, and then you'd call the function `Play(audioSources, pos, dir, impulse, speed)` and it would take care of Sounds and Particles using a Raycast. 

- **GunShooter** is a good demonstration of implementing from **SurfaceEffectsBase**. The `Play` function returns the SurfaceOutputs it finds, and **GunShooter** uses that to relocate the AudioSources to the impact position. If you need your gunfire to be more rapid, you could cycle through a couple AudioSource sets, or perhaps you could use an AudioSource pool.

- **RaycastFeet** / **SpherecastFeet** - For footstep sounds. You can pair it with a customized version of the script **%Examples - Trash%/Example Scripts/SimpleFootsteps.cs** for even easier use. The reason I say to customize the script **SimpleFootsteps.cs**, is because it's currently designed around a single, specific, setup, which might not be how your setup is. Alternatively you could use the script alone, and use animation events to trigger the PlayFootSound(footID) function, however that wouldn't modulate the volume/pitch depending on the speed: walking/running/crouching, so instead you could use a setup like the script: **AnimatorEventFootsteps.cs**

- **CollisionSounds** - For impact and friction sounds/particles, as well as vibration sound.

And for testing/debugging purposes:
- **CastSoundTester** - For Ray/SphereCast testing. You should just use the **"Cast Sound Tester"** prefab.

![cast-sound-tester](https://user-images.githubusercontent.com/45214197/79076232-d249b180-7cf8-11ea-9473-e5bc82276202.png)
- **ArraycastTester** - For testing of weight blending using a line of raycasts. You should just use the **"Arraycast Tester"** prefab. This script is not performant, so you shouldn't leave Arraycast Testers just laying around. They do disable themselves on start though.

![arraycast-tester](https://user-images.githubusercontent.com/45214197/78464251-4d064180-76e7-11ea-9a2a-4173d6529ef7.png)

- **CastSoundPerformanceTester** - Tests how long it takes to sample x number of times. Adding a marker to the object being tested should improve the speeds. You should use the **"Performance Tester"** prefab.
