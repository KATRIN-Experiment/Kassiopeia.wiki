This quick-start guide will demonstrate how to build a particle-tracking simulation using Kassiopeia.  We will use the Quadrupole Trap example that is included with the Kassiopeia distribution.

The operation of Kassiopeia is specified using configuration files written in XML format.  The configuration files for the Quadrupole Trap example can be found in the install directory, at `config/Kassiopeia/QuadrupoleTrap` (or in the source directory at `Kassiopeia/XML/QuadrupoleTrap`).

The quadrupole trap consists of endcap and ring electrodes that combine to produce a quadrupole-shaped electric field, plus a large solenoidal magnet that produces a uniform axial magnetic field.  We will simulate a number of trapped electrons traveling within the trap.  We will use the visualization tools available with Kassiopeia to look at the physical setup, and to see the results of the simulation.

The configuration for the quadrupole trap example is divided into three configuration files for organizational convenience: the physical setup of the simulation is described in `QuadrupoleTrapBasicGeometry.xml`, appearance and electromagnetic properties are added to the geometric elements in `QuadrupoleTrapExtendedGeometry.xml`, and the simulation is configured in `QuadrupoleTrapSimulation.xml`.

### Basic Geometry
We will first proceed step-by-step through the configuration of the geometry.  The general process of defining a geometry is to first describe the necessary shapes, and then place them in the desired arrangement.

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

Next we define the cylinder of the solenoid magnet:
```xml
    <tag name="magnet_tag" name="solenoid_tag">
        <cylinder_tube_space name="solenoid_space" z1="-50.e-3" z2="50.e-3" r1="8.000e-3" r2="9.000e-3" radial_mesh_count="30"/>
    </tag>
```

```xml
    <tag name="cell_tag">
        <cylinder_space name="cell_space" z1="-1.5e-3" z2="1.5e-3" r="4.5e-3"/>
    </tag>
```

```xml
    <tag name="start_tag">
        <disk_surface name="start_surface" r="4.4e-3" z="-2.5e-3"/>
    </tag>
```
```xml
    <tag name="target_tag">
        <disk_surface name="target_surface" r="4.4e-3" z="0."/>
    </tag>
```
```xml
    <tag name="stop_tag">
        <disk_surface name="stop_surface" r="4.4e-3" z="2.49e-3"/>
    </tag>
```
```xml
    <space name="cell_assembly" node="cell_space">
        <surface name="target" node="target_surface"/>
    </space>
```
```xml
    <space name="quadrupole_trap_assembly">  
        <surface name="top_endcap_electrode" node="endcap_electrode_surface"/>
        <surface name="bottom_endcap_electrode" node="endcap_electrode_surface">
                <transformation rotation_euler="0. 180. 0."/>
        </surface>
        <surface name="ring_electrode" node="ring_electrode_surface"/>
        <space name="solenoid" node="solenoid_space"/>
        <space name="cell" tree="cell_assembly"/>
        <surface name="start" node="start_surface"/>
        <surface name="stop" node="stop_surface"/>
    </space>
```

The geometry section is completed with a close-geometry tag:
```xml
</geometry>
```

### Extended Geometry
There are a variety of geometry-related information that can be added to the geometric elements, that goes beyond the definition and placement of shapes.  In the quadrupole trap example this is in a separate file for convenience purposes only.

The extended geometry file starts by including the basic geometry file.  The XML processor in Kassiopeia will read and process all of `QuadrupoleTrapBasicGeometry.xml` at this point.  The next line re-opens the geometry configuration.
```xml
<include path="[config_path]" base="QuadrupoleTrapBasicGeometry.xml"/>

<geometry>
```

As a first extension of the basic geometry, we'll add some colors to the different elements of the geometry.  These will be used for the visualization.
```xml
    <appearance name="app_magnet" color="0 255 96 96" arc="72" spaces="quadrupole_trap_assembly/@magnet_tag"/>
    <appearance name="app_electrode" color="255 128 0 96" arc="72" surfaces="quadrupole_trap_assembly/@electrode_tag"/>
    <appearance name="app_cell" color="96 96 255 96" arc="72" spaces="quadrupole_trap_assembly/@cell_tag"/>
    <appearance name="app_target" color="255 96 255 96" arc="72" surfaces="quadrupole_trap_assembly/@target_tag"/>
    <appearance name="app_start" color="0 255 0 96" arc="72" surfaces="quadrupole_trap_assembly/@start_tag"/>
    <appearance name="app_stop" color="255 0 0 96" arc="72" surfaces="quadrupole_trap_assembly/@stop_tag"/>
```
In the `appearance` tag a few different attributes are defined:
* `name` labels the particular appearance property being defined,
* `color` is a 4-element vector; each element is an integer running from 0 to 255: red, green, blue, transparency,
* `arc`
* `surfaces` specifies which surfaces the appearance properties should be applied to.

For the simulation of charge densities on the electrodes, we'll need to define how the surface is meshed (i.e. divided into smaller, simpler surface shapes). In this case we'll mesh the electrode surfaces with the `axial_mesh` since we have cylindrical symmetry in our simulation.
```xml
    <axial_mesh name="mesh_electrode" surfaces="quadrupole_trap_assembly/@electrode_tag"/>
```

Next we define the boundary conditions that will be used for the electrostatic simulation of the electrodes.
```xml
    <electrostatic_dirichlet name="electrode_endcap" surfaces="quadrupole_trap_assembly/top_endcap_electrode" value="0."/>
    <electrostatic_dirichlet name="electrode_endcap" surfaces="quadrupole_trap_assembly/bottom_endcap_electrode" value="0."/>
    <electrostatic_dirichlet name="electrode_ring" surfaces="quadrupole_trap_assembly/ring_electrode" value="10."/>
```

We specify that the solenoid object is, in fact, an electromagnet, and we give the current in Amps.
```xml
    <electromagnet name="electromagnet_solenoid" spaces="quadrupole_trap_assembly/@solenoid_tag" current="{9.5 * 50000}"/>

</geometry>
```

### Simulation