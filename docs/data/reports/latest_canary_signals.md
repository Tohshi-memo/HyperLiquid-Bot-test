# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T23:37:34.788899+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.8869` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6608` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.6476` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0208` n `13`; crypto_alt avg `-0.3245` n `240`; crypto_major avg `-0.0023` n `8`; equity avg `-0.0452` n `206`; fx avg `-0.0003` n `6`; index avg `-0.012` n `27`; metal avg `-0.0745` n `21`; unknown avg `1.0769` n `1369`
- 1h: commodity avg `-0.2618` n `13`; crypto_alt avg `-0.7357` n `240`; crypto_major avg `-0.6115` n `8`; equity avg `-0.2665` n `206`; fx avg `-0.0153` n `6`; index avg `-0.0616` n `27`; metal avg `-0.1475` n `21`; unknown avg `3.1038` n `1345`
- 4h: commodity avg `-0.341` n `13`; crypto_alt avg `-2.132` n `240`; crypto_major avg `-1.9276` n `8`; equity avg `-0.28` n `206`; fx avg `-0.0091` n `6`; index avg `-0.0407` n `27`; metal avg `-0.2668` n `21`; unknown avg `3.744` n `1197`
- 24h: commodity avg `-0.3466` n `13`; crypto_alt avg `-1.763` n `240`; crypto_major avg `-0.8367` n `8`; equity avg `-0.0742` n `206`; fx avg `-0.0367` n `6`; index avg `-0.0171` n `27`; metal avg `-0.1006` n `21`; unknown avg `172.4983` n `1003`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
