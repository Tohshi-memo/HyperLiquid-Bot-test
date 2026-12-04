# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T22:07:25.561070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.3715` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2061` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.1574` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.7225` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0312` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0207` n `13`; crypto_alt avg `0.0537` n `240`; crypto_major avg `0.1806` n `8`; equity avg `0.1615` n `169`; fx avg `0.0133` n `6`; index avg `0.0107` n `27`; metal avg `0.0429` n `21`; unknown avg `162.1496` n `1244`
- 1h: commodity avg `-0.0507` n `13`; crypto_alt avg `-1.1407` n `240`; crypto_major avg `-1.0245` n `8`; equity avg `0.0301` n `169`; fx avg `0.007` n `6`; index avg `0.0067` n `27`; metal avg `0.0996` n `21`; unknown avg `333.0536` n `1202`
- 4h: commodity avg `-0.0512` n `13`; crypto_alt avg `-1.7819` n `240`; crypto_major avg `-2.2086` n `8`; equity avg `-0.4861` n `169`; fx avg `0.0061` n `6`; index avg `-0.0025` n `27`; metal avg `0.1629` n `21`; unknown avg `-0.5447` n `1135`
- 24h: commodity avg `-0.8965` n `13`; crypto_alt avg `-6.6008` n `240`; crypto_major avg `-7.892` n `8`; equity avg `-4.1723` n `169`; fx avg `0.0216` n `6`; index avg `-0.4842` n `27`; metal avg `0.3102` n `21`; unknown avg `0.5199` n `1021`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
