```xml
<define name="log_path" value="/Users/nsoblath/My_Documents/KATRIN/MC/Kasper/install/log/Kassiopeia/QuadrupoleTrap"/>
<define name="config_path" value="/Users/nsoblath/My_Documents/KATRIN/MC/Kasper/install/config/Kassiopeia/QuadrupoleTrap"/>

<messages>
    <file path="[log_path]" base="QuadrupoleTrapLog.txt"/>
    <message key="k_file" terminal="normal" log="warning"/>
    <message key="k_initialization" terminal="normal" log="warning"/>
    <message key="kg_core" terminal="normal" log="warning"/>
    <message key="kg_shape" terminal="normal" log="warning"/>
    <message key="kg_mesh" terminal="normal" log="warning"/>
    <message key="kg_axial_mesh" terminal="normal" log="warning"/>
    <message key="ks_object" terminal="normal" log="normal"/>
    <message key="ks_operator" terminal="normal" log="normal"/>
    <message key="ks_field" terminal="normal" log="normal"/>
    <message key="ks_generator" terminal="normal" log="normal"/>
    <message key="ks_trajectory" terminal="normal" log="normal"/>
    <message key="ks_interaction" terminal="normal" log="normal"/>
    <message key="ks_terminator" terminal="normal" log="normal"/>
    <message key="ks_writer" terminal="normal" log="normal"/>
    <message key="ks_navigator" terminal="normal" log="normal"/>
    <message key="ks_main" terminal="normal" log="normal"/>
    <message key="ks_run" terminal="normal" log="normal"/>
    <message key="ks_event" terminal="normal" log="normal"/>
    <message key="ks_track" terminal="normal" log="normal"/>
    <message key="ks_step" terminal="normal" log="normal"/>
</messages>
```

```xml
<include path="[config_path]" base="QuadrupoleTrapExtendedGeometry.xml"/>

<geometry>

    <cylinder_space name="world_space" z1="-200.0e-3" z2="200.0e-3" r="200.0e-3"/>

    <space name="world" node="world_space">
        <space name="quadrupole_trap" tree="quadrupole_trap_assembly">
            <transformation rotation_axis_angle="{60.} {90.} {90.}"/>
            <transformation rotation_axis_angle="{45.} {0.} {0.}"/>
            <transformation displacement="{5.e-3} {-5.e-3} {7.e-3}"/>
        </space>
    </space>

</geometry>
```

```xml
<kassiopeia>
```

```xml
    <electromagnet_field_solver
        name="kemfield_b"
        file="QuadrupoleTrapMagnets.kbd"
        system="world/quadrupole_trap"
        spaces="world/quadrupole_trap/@magnet_tag"
    >
        <zonal_harmonic_field_solver
            number_of_bifurcations="-1"
            convergence_ratio=".99"
            convergence_parameter="1.e-15"
            proximity_to_sourcepoint="1.e-12"
            number_of_central_coefficients="500"
            use_fractional_central_sourcepoint_spacing="false"
            central_sourcepoint_spacing="2.e-5"
            central_sourcepoint_start="-50.e-3"
            central_sourcepoint_end="50.e-3"
            number_of_remote_coefficients="200"
            remote_sourcepoint_start="-1.e-1"
            remote_sourcepoint_end="1.e-1"
        />
    </electromagnet_field_solver>
```
   
```xml 
    <electrostatic_field_solver
        name="kemfield_e"
        file="QuadrupoleTrapElectrodes.kbd"
        system="world/quadrupole_trap"
        surfaces="world/quadrupole_trap/@electrode_tag"
        symmetry="axial"
    >
        <robin_hood_bem_solver
            tolerance="1.e-10"
            check_sub_interval="100"
            display_interval="1"
            cache_matrix_elements="true"
        />
        <zonal_harmonic_field_solver
            number_of_bifurcations="-1"
            convergence_ratio=".99"
            convergence_parameter="1.e-15"
            proximity_to_sourcepoint="1.e-12"
            number_of_central_coefficients="500"
            use_fractional_central_sourcepoint_spacing="false"
            central_sourcepoint_spacing="2.e-6"
            central_sourcepoint_start="-3.3e-3"
            central_sourcepoint_end="3.3e-3"
            number_of_remote_coefficients="200"
            remote_sourcepoint_start="-1.e-1"
            remote_sourcepoint_end="1.e-1"
        />
    </electrostatic_field_solver>
```

```xml
    <ksgen_value_fix name="val_energy_fix" value="10."/>
    <ksgen_composite_energy
        name="gen_composite_energy"
        energy_value="val_energy_fix"
    />

    <ksgen_value_set name="val_r_set" value_start="2.e-4" value_stop="1.e-3" value_count="3"/>
    <ksgen_value_set name="val_phi_set" value_start="30" value_stop="360" value_count="12"/>
    <ksgen_value_fix name="val_z_fix" value="-2.5e-3"/>
    <ksgen_composite_position_cylindrical
        name="gen_composite_position_cylindrical"
        space="world/quadrupole_trap"
        r_value="val_r_set"
        phi_value="val_phi_set"
        z_value="val_z_fix"
    />

    <ksgen_value_fix name="val_theta_fix" value="90."/>
    <ksgen_value_fix name="val_phi_fix" value="0."/>
    <ksgen_composite_direction
        name="gen_composite_direction"
        space="world/quadrupole_trap"
        theta_value="val_theta_fix"
        phi_value="val_phi_fix"
    />

    <ksgen_value_fix name="val_time_fix" value="0."/>
    <ksgen_composite_time
        name="gen_composite_time"
        time_value="val_time_fix"
    />

    <ksgen_composite_generator
        name="gen_composite_generator"
        energy="gen_composite_energy"
        position="gen_composite_position_cylindrical"
        direction="gen_composite_direction"
        time="gen_composite_time"
    />

	<!-- trajectories-->
```xml
    <kstraj_trajectory_exact name="trajectory_exact"/>
    <kstraj_interpolator_fast name="interpolator_fast"/>
    <kstraj_integrator_rk8 name="integrator_rk8"/>
    <kstraj_term_propagation name="term_propagation"/>
    <kstraj_control_cyclotron name="control_cyclotron_1_16" fraction="{1. / 16.}"/>
    <kstraj_control_cyclotron name="control_cyclotron_1_64" fraction="{1. / 64.}"/>
```
	<!-- space interactions -->
```xml   
    <ksint_density_constant name="int_density_constant" temperature="300." pressure="3.e0"/>    
    <ksint_calculator_constant name="int_calculator_constant" cross_section="1.e-18"/>
    <ksint_scattering name="int_scattering" density="int_density_constant" calculator="int_calculator_constant"/>
```

    <!-- space navigators -->
```xml
    <ksnav_space name="nav_space" time_tolerance="1.e-6" length_tolerance="1.e-6"/>
    <ksnav_surface name="nav_surface"/>
```

    <!-- surface interactions -->
```xml
    <ksint_surface_specular name="int_surface_specular" probability=".01" reflection_loss="0." transmission_loss="0."/>
    <ksint_surface_diffuse name="int_surface_diffuse" probability=".01" reflection_loss="0." transmission_loss="0."/>
```
    <!-- terminators -->
```xml
    <ksterm_death name="term_death"/>
    <ksterm_max_steps name="term_max_steps" steps="16000000"/>
    <ksterm_max_z name="term_max_z" z="1.e-5"/>
    <ksterm_min_energy name="term_min_energy" energy="2."/>
```
    <!-- writers -->
```xml
    <!--
    <kswrite_root
        name="write_root"
        base="QuadrupoleTrapSimulation.root"
    />
    -->

    <kswrite_vtk
        name="write_vtk"
        base="QuadrupoleTrapSimulation.vtp"
    />
```

    <!-- output -->
```xml
    <ks_output name="step_final_particle" field="final_particle" object="step"/>
    <ks_output name="position" field="position" object="step_final_particle"/>
    <ks_output name="electric_potential" field="electric_potential" object="step_final_particle"/>

    <!--
    <ks_group name="output_step_world_group">
        <ks_output name="step_id" field="step_id" object="step"/>
        <ks_output name="continuous_time" field="continuous_time" object="step"/>
        <ks_output name="continuous_length" field="continuous_length" object="step"/>
        <ks_output name="time" field="time" object="step_final_particle"/>
        <ks_output name="position" field="position" object="step_final_particle"/>
        <ks_output name="momentum" field="momentum" object="step_final_particle"/>
        <ks_output name="magnetic_field" field="magnetic_field" object="step_final_particle"/>
        <ks_output name="electric_field" field="electric_field" object="step_final_particle"/>
        <ks_output name="electric_potential" field="electric_potential" object="step_final_particle"/>
        <ks_output name="kinetic_energy" field="kinetic_energy_ev" object="step_final_particle"/>
    </ks_group>

    <ks_group name="output_step_cell_group">
        <ks_output name="polar_angle_to_z" field="polar_angle_to_z" object="step_final_particle"/>
        <ks_output name="polar_angle_to_b" field="polar_angle_to_b" object="step_final_particle"/>
        <ks_output name="guiding_center_position" field="guiding_center_position" object="step_final_particle"/>
        <ks_output name="orbital_magnetic_moment" field="orbital_magnetic_moment" object="step_final_particle"/>
    </ks_group>
    -->
```

    <!-- regions -->
```xml
    <ks_group name="command_world_group">
        <ks_command parent="root_generator" field="set_generator" child="gen_composite_generator"/>
        <ks_command parent="root_magnetic_field" field="add_magnetic_field" child="kemfield_b"/>
        <ks_command parent="root_electric_field" field="add_electric_field" child="kemfield_e"/>
        <ks_command parent="root_trajectory" field="set_trajectory" child="trajectory_exact"/>
        <ks_command parent="trajectory_exact" field="set_integrator" child="integrator_rk8"/>
        <ks_command parent="trajectory_exact" field="set_interpolator" child="interpolator_fast"/>
        <ks_command parent="trajectory_exact" field="add_term" child="term_propagation"/>
        <ks_command parent="trajectory_exact" field="add_control" child="control_cyclotron_1_16"/>
        <ks_command parent="root_space_navigator" field="set_space_navigator" child="nav_space"/>
        <ks_command parent="root_surface_navigator" field="set_surface_navigator" child="nav_surface"/>
        <ks_command parent="root_terminator" field="add_terminator" child="term_max_steps"/>
        <ks_command parent="root_writer" field="add_writer" child="write_vtk"/>
        <ks_command parent="write_vtk" field="set_point" child="position"/>
        <ks_command parent="write_vtk" field="set_data" child="electric_potential"/>
    </ks_group>
    <space name="nav_world" spaces="world" object="command_world_group"/>

    <ks_group name="command_cell_group">
        <ks_command parent="trajectory_exact" field="remove_control" child="control_cyclotron_1_16"/>
        <ks_command parent="trajectory_exact" field="add_control" child="control_cyclotron_1_64"/>
        <!--
        <ks_command parent="write_root_trees" field="add_step_output" child="output_step_cell_group"/>
        -->
    </ks_group>
    <space name="nav_cell" spaces="world/quadrupole_trap/cell" object="command_cell_group"/>

    <!--
    <ks_group name="command_cell_top_group">
        <ks_command parent="root_terminator" field="add_terminator" child="term_death"/>
    </ks_group>
    <surface name="nav_cell_top" surfaces="world/quadrupole_trap/cell/top" object="command_cell_top_group"/>
    -->

    <!--
    <ks_group name="command_cell_bottom_group">
        <ks_command parent="root_terminator" field="add_terminator" child="term_death"/>
    </ks_group>
    <surface name="nav_cell_bottom" surfaces="world/quadrupole_trap/cell/bottom" object="command_cell_bottom_group"/>
    -->

    <ks_group name="command_stop_group">
        <ks_command parent="root_terminator" field="add_terminator" child="term_death"/>
    </ks_group>
    <surface name="nav_stop" surfaces="world/quadrupole_trap/stop" object="command_stop_group"/>
```

    <!-- simulation -->
```xml
    <simulation
        seed="51385"
        run="1"
        events="1"
        space="world"
    />

</kassiopeia>
```

```xml
<vtk_window 
    name="vtk_window"
    enable_display="true"
    enable_write="true"
    frame_title="KGeoBag Visualization"
    frame_size_x="1024"
    frame_size_y="768"
    frame_color_red=".2"
    frame_color_green=".2"
    frame_color_blue=".2"
    view_angle="45"
    eye_angle="0.5"
    multi_samples="4"
    depth_peeling="10"
>
    <vtk_geometry_painter 
        name="geometry_painter" 
        surfaces="world/quadrupole_trap/#"
    />
    <vtk_track_painter
        name="track_painter"
        writer="write_vtk"
        color="electric_potential"
    />
</vtk_window>
```