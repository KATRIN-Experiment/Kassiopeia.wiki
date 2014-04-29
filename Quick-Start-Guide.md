This quick-start guide will demonstrate how to build a particle-tracking simulation using Kassiopeia.  We will use the Quadrupole Trap example that is included with the Kassiopeia distribution.

The operation of Kassiopeia is specified using configuration files written in XML format.  The configuration files for the Quadrupole Trap example can be found in the install directory, at `config/Kassiopeia/QuadrupoleTrap` (or in the source directory at `Kassiopeia/XML/QuadrupoleTrap`).

The quadrupole trap consists of endcap and ring electrodes that combine to produce a quadrupole-shaped electric field, plus a large solenoidal magnet that produces a uniform axial magnetic field.  We will simulate a number of trapped electrons traveling within the trap.  We will use the visualization tools available with Kassiopeia to look at the physical setup, and to see the results of the simulation.

The physical setup of the simulation is described in `QuadrupoleTrapBasicGeometry.xml`, and the simulation is configured in `QuadrupoleTrapSimulation.xml`.

### Geometry
We will first proceed step-by-step through the configuration of the geometry.

```xml
<geometry>

    <define name="trap_length" value="3.35e-3"/>
    <define name="z_length" value="{[trap_length]}"/>
    <define name="r_length" value="{[trap_length] / sqrt(2.)}"/>
```
The entire setup of the geometry is contained between ```<geometry> . . . </geometry>``` tags.  The next three lines specify some important lengths that will be used throughout this section.  

Note the use of the variable `trap_length`, which is first defined, and then used to specify `z_length` and `r_length`.  To use the value of a variable, the variable name should be placed in square brackets.  The curly braces perform function evaluation.  Any function that can be understood by ROOT's [TFormula](http://root.cern.ch/root/html/TFormula.html) class can be used in Kassiopeia formula evaluation.

Next we setup the electrodes, starting with the endcaps:
```xml
    <tag name="electrode_tag" name="endcap_electrode_tag">
        <rotated_poly_line_surface name="endcap_electrode_surface" rotated_mesh_count="128">
            <poly_line>
                <start_line x1="3.350e-3" y1="0.0" x2="3.636e-3" y2="2.000e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="4.384e-3" y="4.000e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="5.406e-3" y="6.000e-3" line_mesh_count="200" line_mesh_power="1."/>
            </poly_line>
        </rotated_poly_line_surface>
    </tag>
```
Though we know this will be an electrode when used in the simulation, in the context of the geometry, it's just a shape defined by a particular surface.  That surface, of type `rotated_poly_line_surface`, is formed by drawing a line, and rotating it about its start point.  The `poly_line` is made up of three line segments that simulate a curved line.  For the `start_line`, both start- and end-points are specified.  Each `next_line` starts at the previous line's end-point, and specifies its own end-point.  The `line_mesh_count` describes how finely the line should be subdivided, and the `line_mesh_power` describes to what extend the subdivision should be concentrated near the ends of the line (for improved charge distribution calculations later).

This generic endcap electrode shape will later be used to make both the top and bottom endcap electrodes.

Two "tags" have been applied to this object: `electrode_tag` and `endcap_electrode_tag`.  These will be used to refer to groups of objects later in the configuration.

The ring electrode object is defined in a similar way to the endcap electrode:
```xml
    <tag name="electrode_tag" name="ring_electrode_tag">
        <rotated_poly_line_surface name="ring_electrode_surface" rotated_mesh_count="128">
            <poly_line>
                <start_line x1="4.000e-3" y1="7.379e-3" x2="3.000e-3" y2="6.360e-3" line_mesh_count="200" line_mesh_power="1."/>
                <next_line x="2.000e-3" y="5.518e-3" line_mesh_count="100" line_mesh_power="1."/>
                <next_line x="1.000e-3" y="4.944e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="0.000e-3" y="4.738e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="-1.000e-3" y="4.944e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="-2.000e-3" y="5.518e-3" line_mesh_count="50" line_mesh_power="1."/>
                <next_line x="-3.000e-3" y="6.360e-3" line_mesh_count="100" line_mesh_power="1."/>
                <next_line x="-4.000e-3" y="7.379e-3" line_mesh_count="200" line_mesh_power="1."/>
            </poly_line>
        </rotated_poly_line_surface>
    </tag>
```

### Simulation