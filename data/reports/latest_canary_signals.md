# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T11:22:26.276376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1615` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7961` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.729` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.1352` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `-0.0105` n `240`; crypto_major avg `0.0339` n `8`; equity avg `0.0891` n `168`; fx avg `0.0147` n `6`; index avg `0.0141` n `27`; metal avg `0.0609` n `21`; unknown avg `0.0764` n `1265`
- 1h: commodity avg `-0.0649` n `13`; crypto_alt avg `-0.4973` n `240`; crypto_major avg `-1.0715` n `8`; equity avg `-0.2916` n `168`; fx avg `0.0092` n `6`; index avg `-0.0723` n `27`; metal avg `0.0446` n `21`; unknown avg `0.0223` n `1241`
- 4h: commodity avg `-0.1723` n `13`; crypto_alt avg `-1.9881` n `240`; crypto_major avg `-2.9013` n `8`; equity avg `-0.7661` n `168`; fx avg `-0.0174` n `6`; index avg `-0.1052` n `27`; metal avg `0.2602` n `21`; unknown avg `0.9901` n `1085`
- 24h: commodity avg `-0.5532` n `13`; crypto_alt avg `-5.403` n `240`; crypto_major avg `-8.1832` n `8`; equity avg `1.9441` n `168`; fx avg `-0.2781` n `6`; index avg `0.0988` n `27`; metal avg `1.0689` n `21`; unknown avg `215.9566` n `997`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0521`, n `668`, weak_sample_signal
