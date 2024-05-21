<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Exemplary Selection Methods Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        h1 {
            color: #2c3e50;
        }
        h2 {
            color: #34495e;
        }
        h3 {
            color: #7f8c8d;
        }
        pre {
            background-color: #ecf0f1;
            padding: 10px;
            border-radius: 5px;
            overflow-x: auto;
        }
        code {
            color: #c0392b;
        }
    </style>
</head>
<body>

<h1>Exemplary Selection Methods Documentation</h1>

<p>This documentation provides an overview and detailed explanation of the exemplary selection methods used for processing and analyzing data in high-energy physics experiments.</p>

<h2>Imports</h2>

<p>The script imports various modules and functions for array manipulation and data processing:</p>
<pre><code>from typing import Optional
from columnflow.selection import Selector, SelectionResult, selector
from columnflow.util import maybe_import
from columnflow.columnar_util import set_ak_column
from IPython import embed
from httcp.util import trigger_object_matching

np = maybe_import("numpy")
ak = maybe_import("awkward")
</code></pre>

<h2>Function: hlt_path_fired</h2>

<p>The <code>hlt_path_fired</code> function processes a dictionary of High-Level Trigger (HLT) conditions to determine if a given path has fired. It pads and fills missing values to make arrays broadcastable.</p>

<h3>Parameters</h3>
<ul>
    <li><code>dictionary</code> (dict): A dictionary where keys are trigger names and values are lists of trigger results.</li>
</ul>

<h3>Returns</h3>
<p>Returns an Awkward Array with the highest trigger IDs that fired for each event.</p>

<h3>Functionality</h3>
<p>The function performs the following steps:</p>
<ul>
    <li>Calculates the maximum length of the entries in the dictionary to pad shorter entries.</li>
    <li>Pads and fills the entries in the dictionary to ensure they are all the same length.</li>
    <li>Combines the padded entries to determine which triggers have fired.</li>
</ul>

<pre><code>def hlt_path_fired(dictionary):
    if len(dictionary) > 0:        
        max_length = 0
        for key in dictionary.keys():
            if max_length < max(len(entry) for entry in dictionary[key]):
                max_length = max(len(entry) for entry in dictionary[key])
        hlt_condition = {}
        for key in dictionary.keys():
            print(key, dictionary[key])
            hlt_condition[key] = ak.pad_none(dictionary[key], target=max_length)
            hlt_condition[key] = ak.fill_none(hlt_condition[key], -1)
            print(key, hlt_condition[key])

        hlt_trig = list(hlt_condition.values())[0]
        i = 0   
        while i < len(dictionary) - 1:
            hlt_trig = ak.where(list(hlt_condition.values())[i + 1] > list(hlt_condition.values())[i], 
                                list(hlt_condition.values())[i + 1], 
                                list(hlt_condition.values())[i])
            print(hlt_trig)
            i += 1
        HLT_path_fired = hlt_trig
    else:
        print("No trigger matched for this path or no such trigger required")
        HLT_path_fired = ak.Array([])  
    return HLT_path_fired 
</code></pre>

<h2>Function: match_trigobj</h2>

<p>The <code>match_trigobj</code> function is a decorated selector function that matches trigger objects with events and determines which triggers are fired based on given criteria.</p>

<h3>Decorator</h3>
<p>The function is decorated with <code>@selector</code>, specifying the data it uses and produces:</p>
<pre><code>@selector(
    uses={
        "Electron.pt", "Electron.eta", "Electron.phi", "Electron.mass",
        "Muon.pt", "Muon.eta", "Muon.phi", "Muon.mass",
        "Tau.pt", "Tau.eta", "Tau.phi", "Tau.mass",
        "TrigObj.pt", "TrigObj.eta", "TrigObj.phi",
    },
    produces={
        "single_electron_triggered", "cross_electron_triggered", 
        "single_muon_triggered", "cross_muon_triggered",
        "cross_tau_triggered",
    },
    exposed=False
)
</code></pre>

<h3>Parameters</h3>
<ul>
    <li><code>self</code> (Selector): The selector instance.</li>
    <li><code>events</code> (ak.Array): An array of event data.</li>
    <li><code>trigger_results</code> (SelectionResult): Results from trigger selection.</li>
    <li><code>electron_indices</code> (ak.Array): Indices of selected electrons.</li>
    <li><code>muon_indices</code> (ak.Array): Indices of selected muons.</li>
    <li><code>tau_indices</code> (ak.Array): Indices of selected taus.</li>
    <li><code>domatch</code> (Optional[bool]): A boolean flag indicating whether to perform matching. Default is False.</li>
    <li><code>**kwargs</code>: Additional arguments.</li>
</ul>

<h3>Returns</h3>
<p>Returns an updated events array and selected indices for electrons, muons, and taus.</p>

<h3>Functionality</h3>
<p>The function performs the following steps:</p>
<ul>
    <li>Initializes output vectors with false masks.</li>
    <li>Initializes dummy arrays for electron, muon, and tau indices.</li>
    <li>If <code>domatch</code> is True, it processes each trigger separately, matching objects and updating trigger conditions.</li>
    <li>Uses the <code>hlt_path_fired</code> function to determine which triggers are fired for electrons, muons, and taus.</li>
    <li>Sets matched indices and trigger IDs for the selected objects.</li>
    <li>Updates event arrays with the selected indices and trigger conditions.</li>
</ul>

<pre><code>def match_trigobj(
        self: Selector,
        events: ak.Array,
        trigger_results: SelectionResult,
        electron_indices: ak.Array,
        muon_indices: ak.Array,
        tau_indices: ak.Array,
        domatch: Optional[bool] = False,
        **kwargs
) -> ak.Array:
    
    false_mask = (abs(events.event) < 0)
    single_electron_triggered = false_mask
    cross_electron_triggered  = false_mask
    single_muon_triggered = false_mask
    cross_muon_triggered  = false_mask
    cross_tau_triggered  = false_mask

    electron_indices_dummy = electron_indices[:,:0]
    muon_indices_dummy     = muon_indices[:,:0]
    tau_indices_dummy      = tau_indices[:,:0]
    
    matched_idx_e = electron_indices[:,:0]
    matched_idx_mu = muon_indices[:,:0]
    matched_idx_tau = tau_indices[:,:0]
    matched_triggerID_e = electron_indices[:,:0]
    matched_triggerID_mu = muon_indices[:,:0]
    matched_triggerID_tau = tau_indices[:,:0]
    
    hlt_path_fired_e   = {}
    hlt_path_fired_mu  = {}   
    hlt_path_fired_tau = {}      
    if domatch:
        for trigger, trigger_fired, leg_masks in trigger_results.x.trigger_data:
            print(f"trigger: {trigger}")
            print(f"trigger_fired: {trigger_fired}")
            print(f"leg_masks:  {leg_masks}")
            
            is_single_el = trigger.has_tag("single_e")
            is_cross_el  = trigger.has_tag("cross_e_tau")
            is_single_mu = trigger.has_tag("single_mu")
            is_cross_mu  = trigger.has_tag("cross_mu_tau")
            is_cross_tau = trigger.has_tag("cross_tau_tau")
            
            if is_single_mu or is_cross_mu:
                mu_matches_leg0 = None
                muons = events.Muon[muon_indices]
                if is_single_mu:
                    assert trigger.n_legs == len(leg_masks) == 1
                    assert abs(trigger.legs[0].pdg_id) == 13
                    mu_matches_leg0 = trigger_object_matching(muons, events.TrigObj[leg_masks[0]])
                    single_muon_triggered = ak.where(trigger_fired & is_single_mu, True, single_muon_triggered)
                elif is_cross_mu:
                    assert trigger.n_legs == len(leg_masks) == 2
                    assert abs(trigger.legs[0].pdg_id) == 13
                    mu_matches_leg0 = trigger_object_matching(muons, events.TrigObj[leg_masks[0]])
                    cross_muon_triggered = ak.where(trigger_fired & is_cross_mu, True, cross_muon_triggered)
                hlt_path_fired_mu[trigger.hlt_field]= ak.where(mu_matches_leg0, trigger.id,-1)                    

            if is_single_el or is_cross_el:
                el_matches_leg0 = None
                electrons = events.Electron[electron_indices]
                if is_single_el:
                    assert trigger.n_legs == len(leg_masks) == 1
                    assert abs(trigger.legs[0].pdg_id) == 11
                    el_matches_leg0 = trigger_object_matching(electrons, events.TrigObj[leg_masks[0]])
                    single_electron_triggered = ak.where(trigger_fired & is_single_el, True, single_electron_triggered)
                elif is_cross_el:
                    assert trigger.n_legs == len(leg_masks) == 2
                    assert abs(trigger.legs[0].pdg_id) == 11
                    el_matches_leg0 = trigger_object_matching(electrons, events.TrigObj[leg_masks[0]])
                    cross_electron_triggered = ak.where(trigger_fired & is_cross_el, True, cross_electron_triggered)
                hlt_path_fired_e[trigger.hlt_field]= ak.where(el_matches_leg0, trigger.id,-1)

            if is_cross_el or is_cross_mu or is_cross_tau:
                tau_matches = None
                taus = events.Tau[tau_indices]
                if is_cross_el or is_cross_mu:
                    assert trigger.n_legs == len(leg_masks) == 2
                    assert abs(trigger.legs[1].pdg_id) == 15
                    tau_matches_leg1 = trigger_object_matching(taus, events.TrigObj[leg_masks[1]])
                    tau_matches = tau_matches_leg1
                    
                elif is_cross_tau:
                    assert trigger.n_legs == len(leg_masks) == 2
                    assert abs(trigger.legs[0].pdg_id) == 15
                    assert abs(trigger.legs[1].pdg_id) == 15
                    tau_matches_leg0 = trigger_object_matching(taus, events.TrigObj[leg_masks[0]])
                    tau_matches_leg1 = trigger_object_matching(taus, events.TrigObj[leg_masks[1]])
                    tau_matches = tau_matches_leg0 | tau_matches_leg1
                cross_tau_triggered = ak.where(trigger_fired & is_cross_tau, True, cross_tau_triggered)
                hlt_path_fired_tau[trigger.hlt_field]= ak.where(tau_matches, trigger.id,-1)  

    HLT_path_fired_e   = hlt_path_fired(hlt_path_fired_e)
    HLT_path_fired_mu  = hlt_path_fired(hlt_path_fired_mu)
    HLT_path_fired_tau = hlt_path_fired(hlt_path_fired_tau)

    events["single_electron_triggered"] = single_electron_triggered
    events["cross_electron_triggered"]  = cross_electron_triggered
    events["single_muon_triggered"]     = single_muon_triggered
    events["cross_muon_triggered"]      = cross_muon_triggered
    events["cross_tau_triggered"]       = cross_tau_triggered
    </code></pre>

</body>
</html>
