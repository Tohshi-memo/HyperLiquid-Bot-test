# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T07:52:26.221664+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.3316` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.312` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-4.2946` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.9561` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.017` n `13`; crypto_alt avg `-0.0559` n `240`; crypto_major avg `-0.1706` n `8`; equity avg `-0.0666` n `168`; fx avg `-0.0041` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0336` n `21`; unknown avg `157.5916` n `1267`
- 1h: commodity avg `-0.0428` n `13`; crypto_alt avg `-0.8079` n `240`; crypto_major avg `-0.9512` n `8`; equity avg `-0.3209` n `168`; fx avg `0.0024` n `6`; index avg `-0.0672` n `27`; metal avg `-0.203` n `21`; unknown avg `15.4033` n `1243`
- 4h: commodity avg `-0.1226` n `13`; crypto_alt avg `-3.5283` n `240`; crypto_major avg `-4.4172` n `8`; equity avg `-0.4611` n `168`; fx avg `0.0579` n `6`; index avg `-0.1052` n `27`; metal avg `-0.0856` n `21`; unknown avg `0.2489` n `1191`
- 24h: commodity avg `-0.2359` n `13`; crypto_alt avg `-3.5114` n `240`; crypto_major avg `-5.9024` n `8`; equity avg `2.5677` n `168`; fx avg `-0.1526` n `6`; index avg `0.1886` n `27`; metal avg `0.9436` n `21`; unknown avg `237.0252` n `959`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0577`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0442`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0432`, n `668`, weak_sample_signal
