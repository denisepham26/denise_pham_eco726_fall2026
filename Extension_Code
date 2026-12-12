/*______________________________________________________________________________

Denise Pham 24316875
Hunter College
Eco 726 Extension
______________________________________________________________________________*/

cap log close
clear
set more off
cd "/Users/masamune/Desktop/Eco726_Final"
log using "Eco726_DPham_JuryVerdictReplication.log", replace
use "/Users/masamune/Desktop/Eco726_Final/ab_rh_punishment_severity_aejep_main.dta"

*** Uses Stata Package ESTOUT, CSDID, COEFPLOT:
*ssc install estout, replace
*ssc install csdid, replace
*ssc install coefplot, replace


/*==============================================================================

	*** Note: This Dataset Contains 200k+ Observations. Stata May Crash if the
	Entire CSDiD Code is Run at the Same Time If a Range Isn't Specified***

==============================================================================*/



/*_____________________________________________________________________________

			Replication Table 3: Baseline Results Calculations (Page 58)
	
_____________________________________________________________________________*/

preserve

    drop if plea_dummy == 1
    keep if death_sample == 1

    * Panel A: Guilty of Any Offense by Jury

quietly eststo table3A_noncap_all1: reg guilty_jury_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat, ///
    vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3A_noncap_all1


quietly eststo table3A_noncap_all2: reg guilty_jury_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3A_noncap_all2


quietly eststo table3A_noncap_property: reg guilty_jury_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_prop == 1, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3A_noncap_property


quietly eststo table3A_noncap_viol_sex: reg guilty_jury_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_viol == 1 | off_sex == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3A_noncap_viol_sex


quietly eststo table3A_noncap_fraud: reg guilty_jury_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_fraud == 1, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3A_noncap_fraud


    * Panel B: Guilty of Original Offense by Jury

quietly eststo table3B_noncap_all1: reg guilty_jury_dummy_full ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat, ///
    vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy_full if e(sample)
	estadd scalar mean_y = r(mean) : table3B_noncap_all1


quietly eststo table3B_noncap_all2: reg guilty_jury_dummy_full ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy_full if e(sample)
	estadd scalar mean_y = r(mean) : table3B_noncap_all2


quietly eststo table3B_noncap_property: reg guilty_jury_dummy_full ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_prop == 1, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy_full if e(sample)
	estadd scalar mean_y = r(mean) : table3B_noncap_property


quietly eststo table3B_noncap_viol_sex: reg guilty_jury_dummy_full ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_viol == 1 | off_sex == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy_full if e(sample)
	estadd scalar mean_y = r(mean) : table3B_noncap_viol_sex


quietly eststo table3B_noncap_fraud: reg guilty_jury_dummy_full ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if off_fraud == 1, vce(cluster offencesubcat_cat)

quietly summarize guilty_jury_dummy_full if e(sample)
	estadd scalar mean_y = r(mean) : table3B_noncap_fraud


    * Panel C: Guilty of Lesser Offense by Jury

quietly eststo table3C_lesser_all1: reg lesser_guilty_dummy_all ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    if guilty_jury_dummy == 1, vce(cluster offencesubcat_cat)

quietly summarize lesser_guilty_dummy_all if e(sample)
	estadd scalar mean_y = r(mean) : table3C_lesser_all1


quietly eststo table3C_lesser_all2: reg lesser_guilty_dummy_all ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize lesser_guilty_dummy_all if e(sample)
	estadd scalar mean_y = r(mean) : table3C_lesser_all2


quietly eststo table3C_lesser_property: reg lesser_guilty_dummy_all ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & off_prop == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize lesser_guilty_dummy_all if e(sample)
	estadd scalar mean_y = r(mean) : table3C_lesser_property


quietly eststo table3C_lesser_viol_sex: reg lesser_guilty_dummy_all ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & ///
    (off_viol == 1 | off_sex == 1), vce(cluster offencesubcat_cat)

quietly summarize lesser_guilty_dummy_all if e(sample)
	estadd scalar mean_y = r(mean) : table3C_lesser_viol_sex


quietly eststo table3C_lesser_fraud: reg lesser_guilty_dummy_all ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & off_fraud == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize lesser_guilty_dummy_all if e(sample)
	estadd scalar mean_y = r(mean) : table3C_lesser_fraud


    * Panel D: Mercy Recommendation Conditional on Guilty by Jury

quietly eststo table3D_mercy_all1: reg mercy_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    if guilty_jury_dummy == 1, vce(cluster offencesubcat_cat)

quietly summarize mercy_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3D_mercy_all1


quietly eststo table3D_mercy_all2: reg mercy_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize mercy_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3D_mercy_all2


quietly eststo table3D_mercy_property: reg mercy_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & off_prop == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize mercy_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3D_mercy_property


quietly eststo table3D_mercy_viol_sex: reg mercy_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & ///
    (off_viol == 1 | off_sex == 1), vce(cluster offencesubcat_cat)

quietly summarize mercy_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3D_mercy_viol_sex


quietly eststo table3D_mercy_fraud: reg mercy_dummy ///
    i.not_death_punishable i.year i.month i.offencesubcat_cat ///
    num_defendants maledef if guilty_jury_dummy == 1 & off_fraud == 1, ///
    vce(cluster offencesubcat_cat)

quietly summarize mercy_dummy if e(sample)
	estadd scalar mean_y = r(mean) : table3D_mercy_fraud


esttab table3A_noncap_all1 table3A_noncap_all2 ///
    table3A_noncap_property table3A_noncap_viol_sex ///
    table3A_noncap_fraud, ///
    drop(*0.not_death_punishable *.year *.month ///
    *.offencesubcat_cat *num_defendants *maledef *_cons) ///
    cells(b(fmt(4)) se(par fmt(4))) ///
    stats(N r2 mean_y, labels("Observations" "R-Squared" "Mean"))

esttab table3B_noncap_all1 table3B_noncap_all2 ///
    table3B_noncap_property table3B_noncap_viol_sex ///
    table3B_noncap_fraud, ///
    drop(*0.not_death_punishable *.year *.month ///
    *.offencesubcat_cat *num_defendants *maledef *_cons) ///
    cells(b(fmt(4)) se(par fmt(4))) ///
    stats(N r2 mean_y, labels("Observations" "R-Squared" "Mean"))

esttab table3C_lesser_all1 table3C_lesser_all2 ///
    table3C_lesser_property table3C_lesser_viol_sex ///
    table3C_lesser_fraud, ///
    drop(*0.not_death_punishable *.year *.month ///
    *.offencesubcat_cat *num_defendants *maledef *_cons) ///
    cells(b(fmt(4)) se(par fmt(4))) ///
    stats(N r2 mean_y, labels("Observations" "R-Squared" "Mean"))

esttab table3D_mercy_all1 table3D_mercy_all2 ///
    table3D_mercy_property table3D_mercy_viol_sex ///
    table3D_mercy_fraud, ///
    drop(*0.not_death_punishable *.year *.month ///
    *.offencesubcat_cat *num_defendants *maledef *_cons) ///
    cells(b(fmt(4)) se(par fmt(4))) ///
    stats(N r2 mean_y, labels("Observations" "R-Squared" "Mean"))


restore

/*______________________________________________________________________________


					Replication of Event-Study Test of PT and Random 
							Timing Assumptions
						(Figure 6, Page 62 in Journal)
______________________________________________________________________________*/


***Any Offenses***

preserve

	gen first_treat_year = drop1_death
		replace first_treat_year = last_death if missing(first_treat_year)
		replace first_treat_year = 0 if missing(first_treat_year)

	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"

label values offense_group offense_lbl

keep if !missing(offense_group)
keep if death_sample == 1
drop if plea_dummy == 1
keep if !missing(first_treat_year)

tempfile graphtemp
save `graphtemp'

foreach g in 1 2 3 {

    use `graphtemp', clear

    keep if offense_group == `g'

    if `g' == 1 {
        local tag "Property"
    }

    if `g' == 2 {
        local tag "Viol_Sex"
    }

    if `g' == 3 {
        local tag "Fraud"
    }
gen rel_year = year - first_treat_year if first_treat_year > 0

forvalues k = 2/10 {
	gen lead`k' = 0
    }

forvalues k = 1/10 {
        gen lag`k' = 0
    }

gen event0 = 0
    replace lead10 = 1 if rel_year <= -10 & first_treat_year > 0
	
forvalues k = 2/9 {
	replace lead`k' = 1 if rel_year == -`k' & first_treat_year > 0
    }

    replace event0 = 1 if rel_year == 0 & first_treat_year > 0

forvalues k = 1/9 {
	replace lag`k' = 1 if rel_year == `k' & first_treat_year > 0
    }

    replace lag10 = 1 if rel_year >= 10 & first_treat_year > 0

    reg guilty_jury_dummy ///
        lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
        event0 ///
        lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10 ///
        i.year i.month i.offencesubcat_cat ///
        num_defendants maledef, ///
        vce(cluster offencesubcat_cat)
		
estimates store Para_Any_`tag'


coefplot Para_Any_`tag', ///
    keep(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    order(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    coeflabels( ///
        lead10 = "-10" ///
        lead9  = "-9" ///
        lead8  = "-8" ///
        lead7  = "-7" ///
        lead6  = "-6" ///
        lead5  = "-5" ///
        lead4  = "-4" ///
        lead3  = "-3" ///
        lead2  = "-2" ///
        event0 = "0" ///
        lag1   = "1" ///
        lag2   = "2" ///
        lag3   = "3" ///
        lag4   = "4" ///
        lag5   = "5" ///
        lag6   = "6" ///
        lag7   = "7" ///
        lag8   = "8" ///
        lag9   = "9" ///
        lag10  = "10") ///
    vertical ///
	recast(connected) lcolor(red) ///
    yline(0, lcolor(black)) ///
    xline(9.5, lcolor(black)) ///
    ciopts(recast(rcap) lcolor(black)) ///
    msymbol(circle) mcolor(black) ///
    xtitle("Years Relative to Reform") ///
    ytitle("Coefficient and 95% C.I.") ///
    title("Parallel Trends: Any `tag' Offenses") ///
    name(Para_Any_`tag', replace)

graph export "Para_Any_`tag'.png", ///
name(Para_Any_`tag') replace width(2400)

}

use `graphtemp', clear

restore



***Original Offenses***

preserve

	gen first_treat_year = drop1_death
		replace first_treat_year = last_death if missing(first_treat_year)
		replace first_treat_year = 0 if missing(first_treat_year)

	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"

label values offense_group offense_lbl

	keep if !missing(offense_group)
	keep if death_sample == 1
	drop if plea_dummy == 1
	keep if !missing(first_treat_year)

tempfile graphtemp
save `graphtemp'

foreach g in 1 2 3 {

    use `graphtemp', clear

    keep if offense_group == `g'

    if `g' == 1 {
        local tag "Property"
    }

    if `g' == 2 {
        local tag "Viol_Sex"
    }

    if `g' == 3 {
        local tag "Fraud"
    }
gen rel_year = year - first_treat_year if first_treat_year > 0

forvalues k = 2/10 {
	gen lead`k' = 0
    }

forvalues k = 1/10 {
        gen lag`k' = 0
    }

	gen event0 = 0
		replace lead10 = 1 if rel_year <= -10 & first_treat_year > 0
	
	forvalues k = 2/9 {
		replace lead`k' = 1 if rel_year == -`k' & first_treat_year > 0
    }

		replace event0 = 1 if rel_year == 0 & first_treat_year > 0

	forvalues k = 1/9 {
		replace lag`k' = 1 if rel_year == `k' & first_treat_year > 0
    }

    replace lag10 = 1 if rel_year >= 10 & first_treat_year > 0

    reg guilty_jury_dummy_full ///
        lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
        event0 ///
        lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10 ///
        i.year i.month i.offencesubcat_cat ///
        num_defendants maledef, ///
        vce(cluster offencesubcat_cat)

estimates store Para_Original_`tag'


coefplot Para_Original_`tag', ///
    keep(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    order(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    coeflabels( ///
        lead10 = "-10" ///
        lead9  = "-9" ///
        lead8  = "-8" ///
        lead7  = "-7" ///
        lead6  = "-6" ///
        lead5  = "-5" ///
        lead4  = "-4" ///
        lead3  = "-3" ///
        lead2  = "-2" ///
        event0 = "0" ///
        lag1   = "1" ///
        lag2   = "2" ///
        lag3   = "3" ///
        lag4   = "4" ///
        lag5   = "5" ///
        lag6   = "6" ///
        lag7   = "7" ///
        lag8   = "8" ///
        lag9   = "9" ///
        lag10  = "10") ///
    vertical ///
	recast(connected) lcolor(red) ///
    yline(0, lcolor(black)) ///
    xline(9.5, lcolor(black)) ///
    ciopts(recast(rcap) lcolor(black)) ///
    msymbol(circle) mcolor(black) ///
    xtitle("Years Relative to Reform") ///
    ytitle("Coefficient and 95% C.I.") ///
    title("Parallel Trends: Original `tag' Offenses") ///
    name(Para_Original_`tag', replace)

graph export "Para_Original_`tag'.png", ///
name(Para_Original_`tag') replace width(2400)

}

use `graphtemp', clear

restore



***Lesser Offenses***

preserve

	gen first_treat_year = drop1_death
		replace first_treat_year = last_death if missing(first_treat_year)
		replace first_treat_year = 0 if missing(first_treat_year)

	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"

label values offense_group offense_lbl

	keep if !missing(offense_group)
	keep if death_sample == 1
	drop if plea_dummy == 1
	keep if !missing(first_treat_year)

tempfile graphtemp
save `graphtemp'

foreach g in 1 2 3 {

    use `graphtemp', clear

    keep if offense_group == `g'

    if `g' == 1 {
        local tag "Property"
    }

    if `g' == 2 {
        local tag "Viol_Sex"
    }

    if `g' == 3 {
        local tag "Fraud"
    }
gen rel_year = year - first_treat_year if first_treat_year > 0

forvalues k = 2/10 {
	gen lead`k' = 0
    }

forvalues k = 1/10 {
        gen lag`k' = 0
    }

	gen event0 = 0
		replace lead10 = 1 if rel_year <= -10 & first_treat_year > 0
	
forvalues k = 2/9 {
	replace lead`k' = 1 if rel_year == -`k' & first_treat_year > 0
    }

    replace event0 = 1 if rel_year == 0 & first_treat_year > 0

forvalues k = 1/9 {
	replace lag`k' = 1 if rel_year == `k' & first_treat_year > 0
    }

    replace lag10 = 1 if rel_year >= 10 & first_treat_year > 0

    reg lesser_guilty_dummy_all ///
        lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
        event0 ///
        lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10 ///
        i.year i.month i.offencesubcat_cat ///
        num_defendants maledef, ///
        vce(cluster offencesubcat_cat)

estimates store Para_Lesser_`tag'


coefplot Para_Lesser_`tag', ///
    keep(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    order(lead10 lead9 lead8 lead7 lead6 lead5 lead4 lead3 lead2 ///
    event0 lag1 lag2 lag3 lag4 lag5 lag6 lag7 lag8 lag9 lag10) ///
    coeflabels( ///
        lead10 = "-10" ///
        lead9  = "-9" ///
        lead8  = "-8" ///
        lead7  = "-7" ///
        lead6  = "-6" ///
        lead5  = "-5" ///
        lead4  = "-4" ///
        lead3  = "-3" ///
        lead2  = "-2" ///
        event0 = "0" ///
        lag1   = "1" ///
        lag2   = "2" ///
        lag3   = "3" ///
        lag4   = "4" ///
        lag5   = "5" ///
        lag6   = "6" ///
        lag7   = "7" ///
        lag8   = "8" ///
        lag9   = "9" ///
        lag10  = "10") ///
    vertical ///
	recast(connected) lcolor(red) ///
    yline(0, lcolor(black)) ///
    xline(9.5, lcolor(black)) ///
    ciopts(recast(rcap) lcolor(black)) ///
    msymbol(circle) mcolor(black) ///
    xtitle("Years Relative to Reform") ///
    ytitle("Coefficient and 95% C.I.") ///
    title("Parallel Trends: Lesser `tag' Offenses") ///
    name(Para_Lesser_`tag', replace)

graph export "Para_Lesser_`tag'.png", ///
name(Para_Lesser_`tag') replace width(2400)

}

use `graphtemp', clear

restore


/*______________________________________________________________________________

	Extension Staggered Difference-In-Differences Model: Capital Punishment Abolishment
						(Table 3, Page 59 in Journal)
______________________________________________________________________________*/

***Outcome Regression Must Be Used For Fraud because Observations are Not Sufficient

capture program drop count_attgt

program define count_attgt, rclass
    syntax, PANEL(string)

    tempname ATT
    matrix `ATT' = e(attgt)

    local total = rowsof(`ATT')
    local missing = 0

    forvalues i = 1/`total' {
        if missing(`ATT'[`i',4]) {
            local missing = `missing' + 1
        }
    }

    return scalar total = `total'
    return scalar missing = `missing'

    display as text "`panel': " ///
        as result `missing' ///
        as text " missing out of " ///
        as result `total'
end

capture program drop retained_treated_mean

program define retained_treated_mean, rclass
    syntax varname, PANEL(string)

    tempname ATT
    tempvar estimation_sample retained_cell

    matrix `ATT' = e(attgt)
    generate byte `estimation_sample' = e(sample)
    generate byte `retained_cell' = 0

    local total = rowsof(`ATT')

    forvalues i = 1/`total' {
        local cohort = `ATT'[`i',1]
        local period = `ATT'[`i',2]

        if !missing(`ATT'[`i',4]) & `cohort' > 0 & `period' >= `cohort' {
            quietly replace `retained_cell' = 1 ///
                if `estimation_sample' == 1 ///
                & first_treat_year == `cohort' ///
                & year == `period' ///
                & !missing(`varlist')
        }
    }

    quietly summarize `varlist' if `retained_cell'
    local mean = r(mean)
    local N = r(N)

    display as text "`panel' retained treated conviction mean: " ///
        as result %6.4f `mean' ///
        as text " (" as result %6.2f (100*`mean') ///
        as text "%); observations = " as result `N'

    return scalar mean = `mean'
    return scalar N = `N'
end


preserve

	keep if death_sample == 1
	drop if plea_dummy == 1

	gen first_treat_year = drop1_death
		replace first_treat_year = last_death if missing(first_treat_year)
		replace first_treat_year = 0 if missing(first_treat_year)

	tab first_treat_year
	sum year, detail
	tab first_treat_year never_death


* Panel A: Guilty of Any Offense By Jury


quietly csdid guilty_jury_dummy ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A1")
	estat attgt
	count_attgt, panel("A1")
	local missing_A1 = r(missing)
	local total_A1 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A1
	esttab ExtTable3A1


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A2")
	estat attgt
	count_attgt, panel("A2")
	local missing_A2 = r(missing)
	local total_A2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A2
	esttab ExtTable3A2


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A3")
	estat attgt
	count_attgt, panel("A3")
	local missing_A3 = r(missing)
	local total_A3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_AnyOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3A3
	esttab ExtTable3A3


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    & off_viol == 1 ///
    | inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    & off_sex == 1, ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A4")
	estat attgt
	count_attgt, panel("A4")
	local missing_A4 = r(missing)
	local total_A4 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "ViolSex_Parallel_AnyOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3A4
	esttab ExtTable3A4


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & ///
    !missing(offencesubcat_cat, month, num_defendants, maledef), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A5")
	estat attgt
	count_attgt, panel("A5")
	local missing_A5 = r(missing)
	local total_A5 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_AnyOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3A5
	esttab ExtTable3A5

	
/*==============================================================================

	*** Note: The only undefined value for not_death_punishable is for 
	fraud embezzlement.
	This is because it was capital only for Bank of England servants,
	but non-capital for everyone else***

	Since embezzlement was generally non-capital, I believe they were the main 
	part of the control group (always/never treated) and got excluded 
	from the DiD if I were to use !missing(not_death_punishable)
	
	
	* Missing ATT because of no treated observations given specific 
	  treatment/time pair
	* estat attgt to check
==============================================================================*/
	
	
	
* Panel B: Guilty of Original Offense By Jury


quietly csdid guilty_jury_dummy_full ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B1")
	estat attgt
	count_attgt, panel("B1")
	local missing_B1 = r(missing)
	local total_B1 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B1
	esttab ExtTable3B1


quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B2")
	estat attgt
	count_attgt, panel("B2")
	local missing_B2 = r(missing)
	local total_B2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B2
	esttab ExtTable3B2



quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B3")
	estat attgt
	count_attgt, panel("B3")
	local missing_B3 = r(missing)
	local total_B3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_OriginalOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3B3
	esttab ExtTable3B3



quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_viol == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    | inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    & off_sex == 1, ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B4")
	estat attgt
	count_attgt, panel("B4")
	local missing_B4 = r(missing)
	local total_B4 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "ViolSex_Parallel_OriginalOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3B4
	esttab ExtTable3B4



quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B5")
	estat attgt
	count_attgt, panel("B5")
	local missing_B5 = r(missing)
	local total_B5 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_OriginalOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3B5
	esttab ExtTable3B5
	

* Panel C: Guilty of a Lesser Offense by Jury


quietly csdid lesser_guilty_dummy_all ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C1")
	estat attgt
	count_attgt, panel("C1")
	local missing_C1 = r(missing)
	local total_C1 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C1
	esttab ExtTable3C1



quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C2")
	estat attgt
	count_attgt, panel("C2")
	local missing_C2 = r(missing)
	local total_C2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C2
	esttab ExtTable3C2



quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C3")
	estat attgt
	count_attgt, panel("C3")
	local missing_C3 = r(missing)
	local total_C3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_LesserOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3C3
	esttab ExtTable3C3



quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_viol == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    | inrange(year, 1803, 1871) & off_sex == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C4")
	estat attgt
	count_attgt, panel("C4")
	local missing_C4 = r(missing)
	local total_C4 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "ViolSex_Parallel_LesserOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3C4
	esttab ExtTable3C4



quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C5")
	estat attgt
	count_attgt, panel("C5")
	local missing_C5 = r(missing)
	local total_C5 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_LesserOff.png", replace

	estat simple, dropmissing post
	eststo ExtTable3C5
	esttab ExtTable3C5
	

* Panel D: Mercy Recommendation Conditional on Guilty by Jury


quietly csdid mercy_dummy ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D1")
	estat attgt
	count_attgt, panel("D1")
	local missing_D1 = r(missing)
	local total_D1 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D1
	esttab ExtTable3D1



quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D2")
	estat attgt
	count_attgt, panel("D2")
	local missing_D2 = r(missing)
	local total_D2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D2
	esttab ExtTable3D2



quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D3")
	estat attgt
	count_attgt, panel("D3")
	local missing_D3 = r(missing)
	local total_D3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D3
	esttab ExtTable3D3



quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_viol == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat) ///
    | inrange(year, 1803, 1871) & off_sex == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D4")
	estat attgt
	count_attgt, panel("D4")
	local missing_D4 = r(missing)
	local total_D4 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D4
	esttab ExtTable3D4



quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)


	retained_treated_mean mercy_dummy, panel("D5")
	estat attgt
	count_attgt, panel("D5")
	local missing_D5 = r(missing)
	local total_D5 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D5
	esttab ExtTable3D5
	
	
	esttab ExtTable3A1 ExtTable3A2 ExtTable3A3 ExtTable3A4 ExtTable3A5
	esttab ExtTable3B1 ExtTable3B2 ExtTable3B3 ExtTable3B4 ExtTable3B5
	esttab ExtTable3C1 ExtTable3C2 ExtTable3C3 ExtTable3C4 ExtTable3C5
	esttab ExtTable3D1 ExtTable3D2 ExtTable3D3 ExtTable3D4 ExtTable3D5
	
	
* Any and Fraud Redo After Dropping 17 Problematic Embezzlement Cases

drop if off_fraud == 1 & inrange(year, 1803, 1871) ///
    & missing(not_death_punishable) & offencesubcat_cat == 7 ///
    & death_elig == 1

replace never_death = 1 if off_fraud == 1 & missing(not_death_punishable) ///
    & offencesubcat_cat == 7

replace not_death_punishable = 1 if off_fraud == 1 & ///
    never_death == 1 ///
    & offencesubcat_cat == 7

	count if offencesubcat_cat == 7
	tab never_death if off_fraud == 1

quietly csdid guilty_jury_dummy ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A1 Revised")
	estat attgt
	count_attgt, panel("A1 Revised")
	local missing_A1V2 = r(missing)
	local total_A1V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A1V2
	esttab ExtTable3A1V2


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A2 Revised")
	estat attgt
	count_attgt, panel("A2 Revised")
	local missing_A2V2 = r(missing)
	local total_A2V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A2V2
	esttab ExtTable3A2V2


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & ///
    !missing(offencesubcat_cat, month, num_defendants, maledef), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A5 Revised")
	estat attgt
	count_attgt, panel("A5 Revised")
	local missing_A5V2 = r(missing)
	local total_A5V2 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_AnyOffRevised.png", replace

	estat simple, dropmissing post
	eststo ExtTable3A5V2
	esttab ExtTable3A5V2

	
quietly csdid guilty_jury_dummy_full ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B1 Revised")
	estat attgt
	count_attgt, panel("B1 Revised")
	local missing_B1V2 = r(missing)
	local total_B1V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B1V2
	esttab ExtTable3B1V2


quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B2 Revised")
	estat attgt
	count_attgt, panel("B2 Revised")
	local missing_B2V2 = r(missing)
	local total_B2V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B2V2
	esttab ExtTable3B2V2
	
	
quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B5 Revised")
	estat attgt
	count_attgt, panel("B5 Revised")
	local missing_B5V2 = r(missing)
	local total_B5V2 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_OriginalOffRevised.png", replace

	estat simple, dropmissing post
	eststo ExtTable3B5V2
	esttab ExtTable3B5V2

	
quietly csdid lesser_guilty_dummy_all ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C1 Revised")
	estat attgt
	count_attgt, panel("C1 Revised")
	local missing_C1V2 = r(missing)
	local total_C1V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C1V2
	esttab ExtTable3C1V2


quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C2 Revised")
	estat attgt
	count_attgt, panel("C2 Revised")
	local missing_C2V2 = r(missing)
	local total_C2V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C2V2
	esttab ExtTable3C2V2

quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C5 Revised")
	estat attgt
	count_attgt, panel("C5 Revised")
	local missing_C5V2 = r(missing)
	local total_C5V2 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Fraud_Parallel_LesserOffRevised.png", replace

	estat simple, dropmissing post
	eststo ExtTable3C5V2
	esttab ExtTable3C5V2
	

quietly csdid mercy_dummy ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D1 Revised")
	estat attgt
	count_attgt, panel("D1 Revised")
	local missing_D1V2 = r(missing)
	local total_D1V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D1V2
	esttab ExtTable3D1V2


quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D2 Revised")
	estat attgt
	count_attgt, panel("D2 Revised")
	local missing_D2V2 = r(missing)
	local total_D2V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D2V2
	esttab ExtTable3D2V2


quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_fraud == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(reg) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D5 Revised")
	estat attgt
	count_attgt, panel("D5 Revised")
	local missing_D5V2 = r(missing)
	local total_D5V2 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D5V2
	esttab ExtTable3D5V2


	esttab ExtTable3A1V2 ExtTable3A2V2 ExtTable3A3 ExtTable3A4 ExtTable3A5V2
	esttab ExtTable3B1V2 ExtTable3B2V2 ExtTable3B3 ExtTable3B4 ExtTable3B5V2
	esttab ExtTable3C1V2 ExtTable3C2V2 ExtTable3C3 ExtTable3C4 ExtTable3C5V2
	esttab ExtTable3D1V2 ExtTable3D2V2 ExtTable3D3 ExtTable3D4 ExtTable3D5V2

	
* Any and Property Redo After Dropping Larceny

	drop if offencesubcat_cat == 11

quietly csdid guilty_jury_dummy ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A1 Larceny Revised")
	estat attgt
	count_attgt, panel("A1 Larceny Revised")
	local missing_A1V3 = r(missing)
	local total_A1V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A1V3
	esttab ExtTable3A1V3


quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A2 Larceny Revised")
	estat attgt
	count_attgt, panel("A2 Larceny Revised")
	local missing_A2V3 = r(missing)
	local total_A2V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3A2V3
	esttab ExtTable3A2V3
	

quietly csdid guilty_jury_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy, panel("A3 Larceny Revised")
	estat attgt
	count_attgt, panel("A3 Larceny Revised")
	local missing_A3V3 = r(missing)
	local total_A3V3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_AnyOffLar.png", replace

	estat simple, dropmissing post
	eststo ExtTable3A3V3
	esttab ExtTable3A3V3


quietly csdid guilty_jury_dummy_full ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B1 Larceny Revised")
	estat attgt
	count_attgt, panel("B1 Larceny Revised")
	local missing_B1V3 = r(missing)
	local total_B1V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B1V3
	esttab ExtTable3B1V3


quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B2 Larceny Revised")
	estat attgt
	count_attgt, panel("B2 Larceny Revised")
	local missing_B2V3 = r(missing)
	local total_B2V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3B2V3
	esttab ExtTable3B2V3
	
	
quietly csdid guilty_jury_dummy_full num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean guilty_jury_dummy_full, panel("B3 Larceny Revised")
	estat attgt
	count_attgt, panel("B3 Larceny Revised")
	local missing_B3V3 = r(missing)
	local total_B3V3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_OriginalOffLar.png", replace

	estat simple, dropmissing post
	eststo ExtTable3B3V3
	esttab ExtTable3B3V3
	
	
quietly csdid lesser_guilty_dummy_all ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C1 Larceny Revised")
	estat attgt
	count_attgt, panel("C1 Larceny Revised")
	local missing_C1V3 = r(missing)
	local total_C1V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C1V3
	esttab ExtTable3C1V3


quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C2 Larceny Revised")
	estat attgt
	count_attgt, panel("C2 Larceny Revised")
	local missing_C2V3 = r(missing)
	local total_C2V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3C2V3
	esttab ExtTable3C2V3
	
	
quietly csdid lesser_guilty_dummy_all num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & off_prop == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean lesser_guilty_dummy_all, panel("C3 Larceny Revised")
	estat attgt
	count_attgt, panel("C3 Larceny Revised")
	local missing_C3V3 = r(missing)
	local total_C3V3 = r(total)

	estat event, dropmissing post
	csdid_plot
	graph export "Property_Parallel_LesserOffLar.png", replace

	estat simple, dropmissing post
	eststo ExtTable3C3V3
	esttab ExtTable3C3V3	
	
	
quietly csdid mercy_dummy ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D1 Larceny Revised")
	estat attgt
	count_attgt, panel("D1 Larceny Revised")
	local missing_D1V3 = r(missing)
	local total_D1V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D1V3
	esttab ExtTable3D1V3


quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D2 Larceny Revised")
	estat attgt
	count_attgt, panel("D2 Larceny Revised")
	local missing_D2V3 = r(missing)
	local total_D2V3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D2V3
	esttab ExtTable3D2V3	
	
	
quietly csdid mercy_dummy num_defendants maledef ///
    if inrange(year, 1803, 1871) & off_prop == 1 & guilty_jury_dummy == 1 ///
    & !missing(not_death_punishable, month, offencesubcat_cat), ///
    time(year) ///
    gvar(first_treat_year) ///
    method(dr) ///
    notyet ///
    cluster(offencesubcat_cat)

	retained_treated_mean mercy_dummy, panel("D3 Larceny Revised")
	estat attgt
	count_attgt, panel("D3 Larceny Revised")
	local missing_D3V3 = r(missing)
	local total_D3 = r(total)

	estat simple, dropmissing post
	eststo ExtTable3D3V3
	esttab ExtTable3D3V3
	
	
	esttab ExtTable3A1V3 ExtTable3A2V3 ExtTable3A3V3
	esttab ExtTable3B1V3 ExtTable3B2V3 ExtTable3B3V3
	esttab ExtTable3C1V3 ExtTable3C2V3 ExtTable3C3V3
	esttab ExtTable3D1V3 ExtTable3D2V3 ExtTable3D3V3
	
restore


/*______________________________________________________________________________


		Never-Treated Control & Treatment Group Parallel Trends Graphs

______________________________________________________________________________*/

*Treatment Years By Offense Group:

preserve

	keep if death_sample == 1
	drop if plea_dummy == 1


	gen first_treat_year = drop1_death
		replace first_treat_year = last_death if missing(first_treat_year)
		replace first_treat_year = 0 if missing(first_treat_year)
	tab first_treat_year


tab first_treat_year if off_prop == 1 ///
    & inrange(year, 1803, 1871)

tab first_treat_year if (off_viol == 1 | off_sex == 1) ///
    & inrange(year, 1803, 1871)

tab first_treat_year if off_fraud == 1 ///
    & inrange(year, 1803, 1871)

	
restore

***Any Offense Graphs***	

preserve

	keep if death_sample == 1
	drop if plea_dummy == 1

	gen control_group = 1 if never_death == 1 | always_death == 1
		replace control_group = 0 if control_group != 1

	gen treatment_group = 1 if never_death == 0 & always_death == 0
		replace treatment_group = 0 if treatment_group != 1

	
	gen group = .
		replace group = 1 if treatment_group == 1
		replace group = 0 if control_group == 1

	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"
	
	label values offense_group offense_lbl
		keep if !missing(offense_group)
		keep if !missing(not_death_punishable)

	collapse (mean) mean_guilty=guilty_jury_dummy ///
		(count) N=guilty_jury_dummy, ///
		by(year group offense_group)

twoway ///
    (line mean_guilty year if offense_group == 1 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 1 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Any Property Offenses") ///
    xtitle("Year") ///
	xline(1820, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Property_Any, replace)

twoway ///
    (line mean_guilty year if offense_group == 2 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 2 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Any Violent and Sexual Offenses") ///
    xtitle("Year") ///
	xline(1832, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Viol_Sex_Any, replace)

twoway ///
    (line mean_guilty year if offense_group == 3 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 3 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Any Fraud Offenses") ///
    xtitle("Year") ///
	xline(1813, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Fraud_Any, replace)

graph combine Parallel_Property_Any ///
	Parallel_Viol_Sex_Any Parallel_Fraud_Any, ///
    cols(1) ///
    imargin(small) ///
    graphregion(color(white)) ///
    title("Parallel Trends: Guilty Of Any Offense by Jury") ///
    name(Parallel_Any_Combined, replace)

	
restore


***Original Offense Graphs***

preserve
	
	keep if death_sample == 1
	drop if plea_dummy == 1


	gen control_group = 1 if never_death == 1 | always_death == 1
		replace control_group = 0 if control_group != 1

	gen treatment_group = 1 if never_death == 0 & always_death == 0
		replace treatment_group = 0 if treatment_group != 1
	
	gen group = .
		replace group = 1 if treatment_group == 1
		replace group = 0 if control_group == 1


	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"
	
	label values offense_group offense_lbl
		keep if !missing(offense_group)
		keep if !missing(not_death_punishable)
	
	collapse (mean) mean_guilty=guilty_jury_dummy_full ///
		(count) N=guilty_jury_dummy_full, ///
		by(year group offense_group)	
	
	
twoway ///
    (line mean_guilty year if offense_group == 1 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 1 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Original Property Offenses") ///
    xtitle("Year") ///
	xline(1820, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Property_Original, replace)

twoway ///
    (line mean_guilty year if offense_group == 2 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 2 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Original Violent and Sexual Offenses") ///
    xtitle("Year") ///
	xline(1832, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Viol_Sex_Original, replace)

twoway ///
    (line mean_guilty year if offense_group == 3 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 3 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Original Fraud Offenses") ///
    xtitle("Year") ///
	xline(1813, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Fraud_Original, replace)

graph combine Parallel_Property_Original ///
	Parallel_Viol_Sex_Original ///
	Parallel_Fraud_Original, ///
    cols(1) ///
    imargin(small) ///
    graphregion(color(white)) ///
    title("Parallel Trends: Guilty Of Original Offense by Jury") ///
    name(Parallel_Original_Combined, replace)

restore
	
***Lesser Offense Graphs***

preserve
	
	keep if death_sample == 1
	drop if plea_dummy == 1

	gen control_group = 1 if never_death == 1 | always_death == 1
		replace control_group = 0 if control_group != 1

	gen treatment_group = 1 if never_death == 0 & always_death == 0
		replace treatment_group = 0 if treatment_group != 1

	
	gen group = .
		replace group = 1 if treatment_group == 1
		replace group = 0 if control_group == 1

	
	gen byte offense_group = .

		replace offense_group = 1 if off_prop == 1
		replace offense_group = 2 if off_viol == 1 | off_sex == 1
		replace offense_group = 3 if off_fraud == 1

	label define offense_lbl ///
		1 "Property" ///
		2 "Violent and Sexual" ///
		3 "Fraud"
	
	label values offense_group offense_lbl
		keep if !missing(offense_group)
		keep if !missing(not_death_punishable)
	
	collapse (mean) mean_guilty=lesser_guilty_dummy_all ///
		(count) N=guilty_jury_dummy_full, ///
		by(year group offense_group)	
	
		
twoway ///
    (line mean_guilty year if offense_group == 1 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 1 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Lesser Property Offenses") ///
    xtitle("Year") ///
	xline(1820, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Property_Lesser, replace)

twoway ///
    (line mean_guilty year if offense_group == 2 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 2 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Lesser Violent and Sexual Offenses") ///
    xtitle("Year") ///
	xline(1832, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Viol_Sex_Lesser, replace)

twoway ///
    (line mean_guilty year if offense_group == 3 & group == 1, ///
        lcolor(navy) lwidth(medium)) ///
    (line mean_guilty year if offense_group == 3 & group == 0, ///
        lcolor(maroon) lwidth(medium)), ///
    title("Lesser Fraud Offenses") ///
    xtitle("Year") ///
	xline(1813, lcolor(black) lpattern(dash) lwidth(thin)) ///
    ytitle("Mean Guilty Verdict") ///
    ylabel(0(.2)1) ///
    legend(order(1 "Treatment" 2 "Control")) ///
    graphregion(color(white)) ///
    name(Parallel_Fraud_Lesser, replace)

graph combine Parallel_Property_Lesser Parallel_Viol_Sex_Lesser ///
	Parallel_Fraud_Lesser, ///
    cols(1) ///
    imargin(small) ///
    graphregion(color(white)) ///
    title("Parallel Trends: Guilty Of Lesser Offense By Jury") ///
    name(Parallel_Lesser_Combined, replace)	


graph export "Parallel_Property_Any.png", ///
    name(Parallel_Property_Any) replace

graph export "Parallel_Viol_Sex_Any.png", ///
    name(Parallel_Viol_Sex_Any) replace

graph export "Parallel_Fraud_Any.png", ///
    name(Parallel_Fraud_Any) replace

graph export "Parallel_Property_Original.png", ///
    name(Parallel_Property_Original) replace

graph export "Parallel_Viol_Sex_Original.png", ///
    name(Parallel_Viol_Sex_Original) replace

graph export "Parallel_Fraud_Original.png", ///
    name(Parallel_Fraud_Original) replace

graph export "Parallel_Property_Lesser.png", ///
    name(Parallel_Property_Lesser) replace

graph export "Parallel_Viol_Sex_Lesser.png", ///
    name(Parallel_Viol_Sex_Lesser) replace

graph export "Parallel_Fraud_Lesser.png", ///
    name(Parallel_Fraud_Lesser) replace

graph export "Parallel_Any_Combined.png", ///
    name(Parallel_Any_Combined) replace	
	
graph export "Parallel_Original_Combined.png", ///
    name(Parallel_Original_Combined) replace	

graph export "Parallel_Lesser_Combined.png", ///
    name(Parallel_Lesser_Combined) replace


restore	


log close
