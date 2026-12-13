# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T12:07:27.124769+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `72.23` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_crypto_metal_divergence: score `-1.549` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5179` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `-0.1848` n `240`; crypto_major avg `-0.241` n `8`; equity avg `-0.0207` n `169`; fx avg `0.0008` n `6`; index avg `0.0002` n `27`; metal avg `0.0` n `21`; unknown avg `-0.0723` n `1246`
- 1h: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.2689` n `240`; crypto_major avg `-0.2626` n `8`; equity avg `-0.1409` n `169`; fx avg `0.0044` n `6`; index avg `-0.0045` n `27`; metal avg `0.0102` n `21`; unknown avg `0.1187` n `1228`
- 4h: commodity avg `-0.0081` n `13`; crypto_alt avg `-0.7549` n `240`; crypto_major avg `-1.547` n `8`; equity avg `-0.4583` n `169`; fx avg `0.0009` n `6`; index avg `-0.0291` n `27`; metal avg `0.002` n `21`; unknown avg `2.2312` n `1204`
- 24h: commodity avg `0.0731` n `13`; crypto_alt avg `0.4154` n `240`; crypto_major avg `0.0555` n `8`; equity avg `0.1777` n `169`; fx avg `0.0179` n `6`; index avg `0.0174` n `27`; metal avg `0.0438` n `21`; unknown avg `90.7591` n `1107`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1503`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1292`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
