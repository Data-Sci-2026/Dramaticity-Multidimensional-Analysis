# Understand Biber Counts

## Biber's 67 Linguistic Features

Feature	| Description	| Examples
--|--|--
A. Tense and aspect|| 
f_01_past_tense	| Past tense	| She [walked] home.
f_02_perfect_aspect	|Perfect aspect	|She [has] finished.
f_03_present_tense |	Present tense	|She [walks] home.
B. Place and time adverbials||
f_04_place_adverbials|	Place adverbials	|above, beside, outdoors
f_05_time_adverbials	|Time adverbials|	early, instantly, soon
C. Pronouns and pro-verbs||
f_06_first_person_pronouns	|First-person pronouns	|I, me, we, our
f_07_second_person_pronouns	|Second-person |pronouns	you, your
f_08_third_person_pronouns	|Third-person personal pronouns (excluding it)	|he, she, they, them
f_09_pronoun_it|	Pronoun it	|[It] is raining.
f_10_demonstrative_pronoun|	that, this, these, those used as pronouns	|[That] is ridiculous.
f_11_indefinite_pronouns|	Indefinite pronouns|	anybody, nothing, someone
f_12_proverb_do	|Pro-verb do	|She said she would, and she [did].
D. Questions		||
f_13_wh_question|	Direct wh-questions|	[What] did you see?
E. Nominal forms	||	
f_14_nominalizations|	Nominalizations (ending in -tion, -ment, -ness, -ity)|	the [development] of the [proposition]
f_15_gerunds|	Gerunds (-ing forms used as nouns)	|[Running] is good exercise.
f_16_other_nouns	|Other nouns|	the [house], [London]
F. Passives		||
f_17_agentless_passives|	Passives without an agent	|The task [was done].
f_18_by_passives	|Passives with a by-phrase	|The task was done [by] Steve.
G. Stative forms	||	
f_19_be_main_verb|	be as main verb|	The horse [is] big.
f_20_existential_there|	Existential there	|[There] is a problem.
H. Subordination	||	
f_21_that_verb_comp|	that-clauses after a verb|	I said [that] he went.
f_22_that_adj_comp|	that-clauses after an adjective	|I'm glad [that] you like it.
f_23_wh_clause	|wh-clauses	|I believed [what] he told me.
f_24_infinitives|	Infinitives|	She wants [to leave].
f_25_present_participle	|Present participial adverbial clauses|	[Stuffing] his mouth with cookies, Joe ran out the door.
f_26_past_participle	|Past participial adverbial clauses|	[Built] in a single week, the house would stand for fifty years.
f_27_past_participle_whiz	|Past participial reduced relatives|	the solution [produced] by this process
f_28_present_participle_whiz	|Present participial reduced relatives|	the event [causing] this decline
f_29_that_subj|	that relatives in subject position|	the dog [that] bit me
f_30_that_obj	|that relatives in object position|	the dog [that] I saw
f_31_wh_subj	|wh-relatives in subject position	|the man [who] likes popcorn
f_32_wh_obj|	wh-relatives in object position	|the man [who] Sally likes
f_33_pied_piping|	Pied-piping relatives (preposition + relative)|	the manner [in which] he was told
f_34_sentence_relatives|	Sentence relatives	|Bob likes fried mangoes, [which] is disgusting.
f_35_because	|Causal subordinator |because	I stayed [because] it rained.
f_36_though	|Concessive subordinators| although, though	[Although] it rained, we went.
f_37_if|	Conditional subordinators| if, unless	[If] it rains, we'll stay.
f_38_other_adv_sub|	Other adverbial subordinators	|since, while, whereas
I. Prepositional phrases, adjectives and adverbs	||	
f_39_prepositions	|Prepositional phrases|	[on] the table
f_40_adj_attr	|Attributive adjectives	|the [big] horse
f_41_adj_pred	|Predicative adjectives	|The horse is [big].
f_42_adverbs	|Other adverbs |(not counted as place or time adverbials, downtoners, hedges or amplifiers)	She ran [quickly].
J. Lexical specificity		||
f_43_type_token	|Type/token ratio (punctuation and numbers excluded)|	—
f_44_mean_word_length	|Mean word length in letters|	—
K. Lexical classes	||	
f_45_conjuncts	|Conjuncts|	consequently, furthermore, however
f_46_downtoners	|Downtoners	|barely, nearly, slightly
f_47_hedges|	Hedges|	at about, something like, maybe
f_48_amplifiers|	Amplifiers|	absolutely, extremely, perfectly
f_49_emphatics	|Emphatics|	a lot, for sure, really
f_50_discourse_particles	|Discourse particles	|sentence-initial well, now, anyway
f_51_demonstratives	|Demonstratives |before a noun	[this] book
L. Modals		||
f_52_modal_possibility|	Possibility modals|	can, may, might, could
f_53_modal_necessity	|Necessity modals	|ought, should, must
f_54_modal_predictive	|Predictive modals|	will, would, shall
M. Specialized verb classes		||
f_55_verb_public|	Public verbs	|assert, declare, mention
f_56_verb_private	|Private verbs|	assume, believe, doubt, know
f_57_verb_suasive	|Suasive verbs|	command, insist, propose
f_58_verb_seem|	seem and appear	|She [seems] tired.
N. Reduced forms and dispreferred structures	||	
f_59_contractions	|Contractions	|don't, I'll, she's
f_60_that_deletion|	Subordinator that deletion	|I think [he went].
f_61_stranded_preposition	|Stranded prepositions|	the candidate that I was thinking [of]
f_62_split_infinitive	|Split infinitives (negation alone is not counted)|	He wants [to convincingly prove] that…
f_63_split_auxiliary|	Split auxiliaries|	They [were apparently shown] to…
O. Coordination		||
f_64_phrasal_coordination|	Phrasal coordination (N and N, Adj and Adj, V and V, Adv and Adv)	|apples [and] pears
f_65_clausal_coordination	|Independent clause coordination|	It rained, [and] we stayed home.
P. Negation		||
f_66_neg_synthetic	|Synthetic negation	|[No] answer is good enough for Jones.
f_67_neg_analytic	|Analytic negation	|That is[n't] good enough.


## Pseudobiber Dictionary

For counts that require a word or tag list, below are the exact lists used to count the features.
```
$f_01_past_tense
[1] "*_vbd"

$f_03_present_tense
[1] "*_vbz" "*_vbp"

$f_04_place_adverbials
 [1] "aboard_r*"      "above_r*"       "abroad_r*"      "across_r*"      "ahead_r*"      
 [6] "alongside_r*"   "around_r*"      "ashore_r*"      "astern_r*"      "away_r*"       
[11] "behind_r*"      "below_r*"       "beneath_r*"     "beside_r*"      "downhill_r*"   
[16] "downstairs_r*"  "downstream_r*"  "east_r*"        "far_r*"         "hereabouts_r*" 
[21] "indoors_r*"     "inland_r*"      "inshore_r*"     "inside_r*"      "locally_r*"    
[26] "near_r*"        "nearby_r*"      "north_r*"       "nowhere_r*"     "outdoors_r*"   
[31] "outside_r*"     "overboard_r*"   "overland_r*"    "overseas_r*"    "south_r*"      
[36] "underfoot_r*"   "underground_r*" "underneath_r*"  "uphill_r*"      "upstairs_r*"   
[41] "upstream_r*"    "west_r*"        "aboard_i*"      "above_i*"       "abroad_i*"     
[46] "across_i*"      "alongside_i*"   "around_i*"      "behind_i*"      "below_i*"      
[51] "beneath_i*"     "beside_i*"      "inside_i*"      "near_i*"        "nearby_i*"     
[56] "outside_i*"     "underneath_i*" 

$f_05_time_adverbials
 [1] "again_r*"          "earlier_r*"        "early_r*"          "eventually_r*"    
 [5] "formerly_r*"       "immediately_r*"    "initially_r*"      "instantly_r*"     
 [9] "late_r*"           "lately_r*"         "later_r*"          "momentarily_r*"   
[13] "now_r*"            "nowadays_r*"       "once_r*"           "originally_r*"    
[17] "presently_r*"      "previously_r*"     "recently_r*"       "shortly_r*"       
[21] "simultaneously_r*" "subsequently_r*"   "today_r*"          "to-day_r*"        
[25] "tomorrow_r*"       "to-morrow_r*"      "tonight_r*"        "to-night_r*"      
[29] "yesterday_r*"     

$f_06_first_person_pronouns
[1] "i_prp*"         "me_prp*"        "us_prp*"        "my_prp*"        "we_prp*"       
[6] "our_prp*"       "myself_prp*"    "ourselves_prp*"

$f_07_second_person_pronouns
[1] "you_prp*"        "your_prp*"       "yourself_prp*"   "yourselves_prp*" "thy_prp*"       
[6] "thee_prp*"       "thyself_prp*"    "thou_prp*"      

$f_08_third_person_pronouns
 [1] "she_prp*"        "he_prp*"         "they_prp*"       "her_prp*"       
 [5] "him_prp*"        "them_prp*"       "his_prp*"        "their_prp*"     
 [9] "himself_prp*"    "herself_prp*"    "themselves_prp*"

$f_09_pronoun_it
[1] "it_prp*"     "its_prp*"    "itself_prp*"

$f_11_indefinite_pronouns
 [1] "anybody_*"    "anyone_*"     "anything_*"   "everybody_*"  "everyone_*"  
 [6] "everything_*" "nobody_*"     "none_*"       "nothing_*"    "nowhere_*"   
[11] "somebody_*"   "someone_*"    "something_*" 

$f_20_existential_there
[1] "there_ex"

$f_24_infinitives
[1] "to_to"

$f_33_pied_piping
[1] "*_in who_w*"   "*_in whom_w*"  "*_in whose_w*" "*_in which_w*"

$f_36_though
[1] "though_in"   "although_in" "tho_in"     

$f_37_if
[1] "if_in"     "unless_in"

$f_42_adverbs
[1] "*_rb*" "*_wrb"

$f_45_conjuncts
 [1] "alternatively_*"           "consequently_*"            "conversely_*"             
 [4] "e.g._*"                    "furthermore_*"             "hence_*"                  
 [7] "however_*"                 "i.e._*"                    "instead_*"                
[10] "likewise_*"                "moreover_*"                "namely_*"                 
[13] "nevertheless_*"            "nonetheless_*"             "notwithstanding_*"        
[16] "otherwise_*"               "similarly_*"               "therefore_*"              
[19] "thus_*"                    "viz._*"                    "in_* comparison_*"        
[22] "in_* contrast_*"           "in_* particular_*"         "in_* addition_*"          
[25] "in_* conclusion_*"         "in_* consequence_*"        "in_* sum_*"               
[28] "in_* summary_*"            "for_* example_*"           "for_* instance_*"         
[31] "instead_* of_*"            "by_* contrast_*"           "by_* comparison_*"        
[34] "in_* any_* event_*"        "in_* any_* case_*"         "in_* other_* words_*"     
[37] "as_* a_* result_*"         "as_* a_* consequence_*"    "on_* the_* contrary_*"    
[40] "on_* the_* other_* hand_*" "_punct_ else_*"            "_punct_ altogether_*"     
[43] "_punct_ rather_*"         

$f_46_downtoners
 [1] "almost_*"      "barely_*"      "hardly_*"      "merely_*"      "mildly_*"     
 [6] "nearly_*"      "only_*"        "partially_*"   "partly_*"      "practically_*"
[11] "scarcely_*"    "slightly_*"    "somewhat_*"   

$f_47_hedges
[1] "maybe_*"            "at_* about_*"       "something_* like_*" "more_* or_* less_*"
[5] "sort_* of_*"        "kind_* of_*"       

$f_48_amplifiers
 [1] "absolutely_*"  "altogether_*"  "completely_*"  "definitely_*"  "drastically_*"
 [6] "enormously_*"  "entirely_*"    "extremely_*"   "fully_*"       "greatly_*"    
[11] "highly_*"      "intensely_*"   "perfectly_*"   "strongly_*"    "thoroughly_*" 
[16] "totally_*"     "utterly_*"     "very_*"       

$f_49_emphatics
 [1] "just_*"         "really_*"       "most_*"         "more_*"         "a_* lot_*"     
 [6] "for_* sure_*"   "such_* a_*"     "real_ *_*jj"    "so_* *_jj"      "do_vb* *_v*"   
[11] "does_vb* *_v*"  "doing_vb* *_v*" "did_vb* *_v*"  

$f_50_discourse_particles
[1] "_punct_ well_*"    "_punct_ now_*"     "_punct_ anyhow_*"  "_punct_ anyways_*"

$f_52_modal_possibility
[1] "can_md"   "ca_md"    "may_md"   "might_md" "could_md"

$f_53_modal_necessity
[1] "ought_md"  "should_md" "must_md"  

$f_54_modal_predictive
[1] "will_md"  "would_md" "shall_md" "'d_md"    "'ll_md"   "wo_md"    "sha_md"  

$f_55_verb_public
  [1] "acknowledge_v*"   "acknowledged_v*"  "acknowledges_v*"  "acknowledging_v*"
  [5] "add_v*"           "adds_v*"          "adding_v*"        "added_v*"        
  [9] "admit_v*"         "admits_v*"        "admitting_v*"     "admitted_v*"     
 [13] "affirm_v*"        "affirms_v*"       "affirming_v*"     "affirmed_v*"     
 [17] "agree_v*"         "agrees_v*"        "agreeing_v*"      "agreed_v*"       
 [21] "allege_v*"        "alleges_v*"       "alleging_v*"      "alleged_v*"      
 [25] "announce_v*"      "announces_v*"     "announcing_v*"    "announced_v*"    
 [29] "argue_v*"         "argues_v*"        "arguing_v*"       "argued_v*"       
 [33] "assert_v*"        "asserts_v*"       "asserting_v*"     "asserted_v*"     
 [37] "bet_v*"           "bets_v*"          "betting_v*"       "boast_v*"        
 [41] "boasts_v*"        "boasting_v*"      "boasted_v*"       "certify_v*"      
 [45] "certifies_v*"     "certifying_v*"    "certified_v*"     "claim_v*"        
 [49] "claims_v*"        "claiming_v*"      "claimed_v*"       "comment_v*"      
 [53] "comments_v*"      "commenting_v*"    "commented_v*"     "complain_v*"     
 [57] "complains_v*"     "complaining_v*"   "complained_v*"    "concede_v*"      
 [61] "concedes_v*"      "conceding_v*"     "conceded_v*"      "confess_v*"      
 [65] "confesses_v*"     "confessing_v*"    "confessed_v*"     "confide_v*"      
 [69] "confides_v*"      "confiding_v*"     "confided_v*"      "confirm_v*"      
 [73] "confirms_v*"      "confirming_v*"    "confirmed_v*"     "contend_v*"      
 [77] "contends_v*"      "contending_v*"    "contended_v*"     "convey_v*"       
 [81] "conveys_v*"       "conveying_v*"     "conveyed_v*"      "declare_v*"      
 [85] "declares_v*"      "declaring_v*"     "declared_v*"      "deny_v*"         
 [89] "denies_v*"        "denying_v*"       "denied_v*"        "disclose_v*"     
 [93] "discloses_v*"     "disclosing_v*"    "disclosed_v*"     "exclaim_v*"      
 [97] "exclaims_v*"      "exclaiming_v*"    "exclaimed_v*"     "explain_v*"      
[101] "explains_v*"      "explaining_v*"    "explained_v*"     "forecast_v*"     
[105] "forecasts_v*"     "forecasting_v*"   "forecasted_v*"    "foretell_v*"     
[109] "foretells_v*"     "foretelling_v*"   "foretold_v*"      "guarantee_v*"    
[113] "guarantees_v*"    "guaranteeing_v*"  "guaranteed_v*"    "hint_v*"         
[117] "hints_v*"         "hinting_v*"       "hinted_v*"        "insist_v*"       
[121] "insists_v*"       "insisting_v*"     "insisted_v*"      "maintain_v*"     
[125] "maintains_v*"     "maintaining_v*"   "maintained_v*"    "mention_v*"      
[129] "mentions_v*"      "mentioning_v*"    "mentioned_v*"     "object_v*"       
[133] "objects_v*"       "objecting_v*"     "objected_v*"      "predict_v*"      
[137] "predicts_v*"      "predicting_v*"    "predicted_v*"     "proclaim_v*"     
[141] "proclaims_v*"     "proclaiming_v*"   "proclaimed_v*"    "promise_v*"      
[145] "promises_v*"      "promising_v*"     "promised_v*"      "pronounce_v*"    
[149] "pronounces_v*"    "pronouncing_v*"   "pronounced_v*"    "prophesy_v*"     
[153] "prophesies_v*"    "prophesying_v*"   "prophesied_v*"    "protest_v*"      
[157] "protests_v*"      "protesting_v*"    "protested_v*"     "remark_v*"       
[161] "remarks_v*"       "remarking_v*"     "remarked_v*"      "repeat_v*"       
[165] "repeats_v*"       "repeating_v*"     "repeated_v*"      "reply_v*"        
[169] "replies_v*"       "replying_v*"      "replied_v*"       "report_v*"       
[173] "reports_v*"       "reporting_v*"     "reported_v*"      "say_v*"          
[177] "says_v*"          "saying_v*"        "said_v*"          "state_v*"        
[181] "states_v*"        "stating_v*"       "stated_v*"        "submit_v*"       
[185] "submits_v*"       "submitting_v*"    "submitted_v*"     "suggest_v*"      
[189] "suggests_v*"      "suggesting_v*"    "suggested_v*"     "swear_v*"        
[193] "swears_v*"        "swearing_v*"      "swore_v*"         "sworn_v*"        
[197] "testify_v*"       "testifies_v*"     "testifying_v*"    "testified_v*"    
[201] "vow_v*"           "vows_v*"          "vowing_v*"        "vowed_v*"        
[205] "warn_v*"          "warns_v*"         "warning_v*"       "warned_v*"       
[209] "write_v*"         "writes_v*"        "writing_v*"       "wrote_v*"        
[213] "written_v*"       "retort_v*"        "retorts_v*"       "retorting_*"     
[217] "retorted_v*"     

$f_56_verb_private
  [1] "accept_v*"        "accepts_v*"       "accepting_v*"     "accepted_v*"     
  [5] "anticipate_v*"    "anticipates_v*"   "anticipating_v*"  "anticipated_v*"  
  [9] "ascertain_v*"     "ascertains_v*"    "ascertaining_v*"  "ascertained_v*"  
 [13] "assume_v*"        "assumes_v*"       "assuming_v*"      "assumed_v*"      
 [17] "believe_v*"       "believes_v*"      "believing_v*"     "believed_v*"     
 [21] "calculate_v*"     "calculates_v*"    "calculating_v*"   "calculated_v*"   
 [25] "check_v*"         "checks_v*"        "checking_v*"      "checked_v*"      
 [29] "conclude_v*"      "concludes_v*"     "concluding_v*"    "concluded_v*"    
 [33] "conjecture_v*"    "conjectures_v*"   "conjecturing_v*"  "conjectured_v*"  
 [37] "consider_v*"      "considers_v*"     "considering_v*"   "considered_v*"   
 [41] "decide_v*"        "decides_v*"       "deciding_v*"      "decided_v*"      
 [45] "deduce_v*"        "deduces_v*"       "deducing_v*"      "deduced_v*"      
 [49] "deem_v*"          "deems_v*"         "deeming_v*"       "deemed_v*"       
 [53] "demonstrate_v*"   "demonstrates_v*"  "demonstrating_v*" "demonstrated_v*" 
 [57] "determine_v*"     "determines_v*"    "determining_v*"   "determined_v*"   
 [61] "discern_v*"       "discerns_v*"      "discerning_v*"    "discerned_v*"    
 [65] "discover_v*"      "discovers_v*"     "discovering_v*"   "discovered_v*"   
 [69] "doubt_v*"         "doubts_v*"        "doubting_v*"      "doubted_v*"      
 [73] "dream_v*"         "dreams_v*"        "dreaming_v*"      "dreamt_v*"       
 [77] "dreamed_v*"       "ensure_v*"        "ensures_v*"       "ensuring_v*"     
 [81] "ensured_v*"       "establish_v*"     "establishes_v*"   "establishing_v*" 
 [85] "established_v*"   "estimate_v*"      "estimates_v*"     "estimating_v*"   
 [89] "estimated_v*"     "expect_v*"        "expects_v*"       "expecting_v*"    
 [93] "expected_v*"      "fancy_v*"         "fancies_v*"       "fancying_v*"     
 [97] "fancied_v*"       "fear_v*"          "fears_v*"         "fearing_v*"      
[101] "feared_v*"        "feel_v*"          "feels_v*"         "feeling_v*"      
[105] "felt_v*"          "find_v*"          "finds_v*"         "finding_v*"      
[109] "found_v*"         "foresee_v*"       "foresees_v*"      "foreseeing_v*"   
[113] "foresaw_v*"       "forget_v*"        "forgets_v*"       "forgetting_v*"   
[117] "forgot_v*"        "forgotten_v*"     "gather_v*"        "gathers_v*"      
[121] "gathering_v*"     "gathered_v*"      "guess_v*"         "guesses_v*"      
[125] "guessing_v*"      "guessed_v*"       "hear_v*"          "hears_v*"        
[129] "hearing_v*"       "heard_v*"         "hold_v*"          "holds_v*"        
[133] "holding_v*"       "held_v*"          "hope_v*"          "hopes_v*"        
[137] "hoping_v*"        "hoped_v*"         "imagine_v*"       "imagines_v*"     
[141] "imagining_v*"     "imagined_v*"      "imply_v*"         "implies_v*"      
[145] "implying_v*"      "implied_v*"       "indicate_v*"      "indicates_v*"    
[149] "indicating_v*"    "indicated_v*"     "infer_v*"         "infers_v*"       
[153] "inferring_v*"     "inferred_v*"      "insure_v*"        "insures_v*"      
[157] "insuring_v*"      "insured_v*"       "judge_v*"         "judges_v*"       
[161] "judging_v*"       "judged_v*"        "know_v*"          "knows_v*"        
[165] "knowing_v*"       "knew_v*"          "known_v*"         "learn_v*"        
[169] "learns_v*"        "learning_v*"      "learnt_v*"        "learned_v*"      
[173] "mean_v*"          "means_v*"         "meaning_v*"       "meant_v*"        
[177] "note_v*"          "notes_v*"         "noting_v*"        "noted_v*"        
[181] "notice_v*"        "notices_v*"       "noticing_v*"      "noticed_v*"      
[185] "observe_v*"       "observes_v*"      "observing_v*"     "observed_v*"     
[189] "perceive_v*"      "perceives_v*"     "perceiving_v*"    "perceived_v*"    
[193] "presume_v*"       "presumes_v*"      "presuming_v*"     "presumed_v*"     
[197] "presuppose_v*"    "presupposes_v*"   "presupposing_v*"  "presupposed_v*"  
[201] "pretend_v*"       "pretend_v*"       "pretending_v*"    "pretended_v*"    
[205] "prove_v*"         "proves_v*"        "proving_v*"       "proved_v*"       
[209] "realize_v*"       "realise_v*"       "realising_v*"     "realizing_v*"    
[213] "realises_v*"      "realizes_v*"      "realised_v*"      "realized_v*"     
[217] "reason_v*"        "reasons_v*"       "reasoning_v*"     "reasoned_v*"     
[221] "recall_v*"        "recalls_v*"       "recalling_v*"     "recalled_v*"     
[225] "reckon_v*"        "reckons_v*"       "reckoning_v*"     "reckoned_v*"     
[229] "recognize_v*"     "recognise_v*"     "recognizes_v*"    "recognises_v*"   
[233] "recognizing_v*"   "recognising_v*"   "recognized_v*"    "recognised_v*"   
[237] "reflect_v*"       "reflects_v*"      "reflecting_v*"    "reflected_v*"    
[241] "remember_v*"      "remembers_v*"     "remembering_v*"   "remembered_v*"   
[245] "reveal_v*"        "reveals_v*"       "revealing_v*"     "revealed_v*"     
[249] "see_v*"           "sees_v*"          "seeing_v*"        "saw_v*"          
[253] "seen_v*"          "sense_v*"         "senses_v*"        "sensing_v*"      
[257] "sensed_v*"        "show_v*"          "shows_v*"         "showing_v*"      
[261] "showed_v*"        "shown_v*"         "signify_v*"       "signifies_v*"    
[265] "signifying_v*"    "signified_v*"     "suppose_v*"       "supposes_v*"     
[269] "supposing_v*"     "supposed_v*"      "suspect_v*"       "suspects_v*"     
[273] "suspecting_v*"    "suspected_v*"     "think_v*"         "thinks_v*"       
[277] "thinking_v*"      "thought_v*"       "understand_v*"    "understands_v*"  
[281] "understanding_v*" "understood_v*"   

$f_57_verb_suasive
  [1] "agree_v*"        "agrees_v*"       "agreeing_v*"     "agreed_v*"      
  [5] "allow_v*"        "allows_v*"       "allowing_v*"     "allowed_v*"     
  [9] "arrange_v*"      "arranges_v*"     "arranging_v*"    "arranged_v*"    
 [13] "ask_v*"          "asks_v*"         "asking_v*"       "asked_v*"       
 [17] "beg_v*"          "begs_v*"         "begging_v*"      "begged_v*"      
 [21] "command_v*"      "commands_v*"     "commanding_v*"   "commanded_v*"   
 [25] "concede_v*"      "concedes_v*"     "conceding_v*"    "conceded_v*"    
 [29] "decide_v*"       "decides_v*"      "deciding_v*"     "decided_v*"     
 [33] "decree_v*"       "decrees_v*"      "decreeing_v*"    "decreed_v*"     
 [37] "demand_v*"       "demands_v*"      "demanding_v*"    "demanded_v*"    
 [41] "desire_v*"       "desires_v*"      "desiring_v*"     "desired_v*"     
 [45] "determine_v*"    "determines_v*"   "determining_v*"  "determined_v*"  
 [49] "enjoin_v*"       "enjoins_v*"      "enjoining_v*"    "enjoined_v*"    
 [53] "ensure_v*"       "ensures_v*"      "ensuring_v*"     "ensured_v*"     
 [57] "entreat_v*"      "entreats_v*"     "entreating_v*"   "entreated_v*"   
 [61] "grant_v*"        "grants_v*"       "granting_v*"     "granted_v*"     
 [65] "insist_v*"       "insists_v*"      "insisting_v*"    "insisted_v*"    
 [69] "instruct_v*"     "instructs_v*"    "instructing_v*"  "instructed_v*"  
 [73] "intend_v*"       "intends_v*"      "intending_v*"    "intended_v*"    
 [77] "move_v*"         "moves_v*"        "moving_v*"       "moved_v*"       
 [81] "ordain_v*"       "ordains_v*"      "ordaining_v*"    "ordained_v*"    
 [85] "order_v*"        "orders_v*"       "ordering_v*"     "ordered_v*"     
 [89] "pledge_v*"       "pledges_v*"      "pledging_v*"     "pledged_v*"     
 [93] "pray_v*"         "prays_v*"        "praying_v*"      "prayed_v*"      
 [97] "prefer_v*"       "prefers_v*"      "preferring_v*"   "preferred_v*"   
[101] "pronounce_v*"    "pronounces_v*"   "pronouncing_v*"  "pronounced_v*"  
[105] "propose_v*"      "proposes_v*"     "proposing_v*"    "proposed_v*"    
[109] "recommend_v*"    "recommends_v*"   "recommending_v*" "recommended_v*" 
[113] "request_v*"      "requests_v*"     "requesting_v*"   "requested_v*"   
[117] "require_v*"      "requires_v*"     "requiring_v*"    "required_v*"    
[121] "resolve_v*"      "resolves_v*"     "resolving_v*"    "resolved_v*"    
[125] "rule_v*"         "rules_v*"        "ruling_v*"       "ruled_v*"       
[129] "stipulate_v*"    "stipulates_v*"   "stipulating_v*"  "stipulated_v*"  
[133] "suggest_v*"      "suggests_v*"     "suggesting_v*"   "suggested_v*"   
[137] "urge_v*"         "urges_v*"        "urging_v*"       "urged_v*"       
[141] "vote_v*"         "votes_v*"        "voting_v*"       "voted_v*"       

$f_58_verb_seem
[1] "seem_v*"      "seems_v*"     "seeming_v*"   "seemed_v*"    "appear_v*"    "appears_v*"  
[7] "appearing_v*" "appeared_v*" 

$f_59_contractions
[1] "'*_v*" "'*_md" "n't_*"

$f_66_neg_synthetic
[1] "no_* *_jj" "no_* *_n*" "neither_*" "nor_*"    

$f_67_neg_analytic
[1] "not_*" "n't_*"
```

## References

Biber, D. (1985). Investigating macroscopic textual variation through multifeature/multidimensional analyses. Linguistics, 23(2), 337–360. https://doi.org/10.1515/ling.1985.23.2.337

Biber, D. (1988). Variation across speech and writing. Cambridge University Press. https://doi.org/10.1017/CBO9780511621024

Brown, D. W., & Reinhart, A. (2024). pseudobibeR: Aggregate counts of linguistic features. R package. https://github.com/browndw/pseudobibeR
