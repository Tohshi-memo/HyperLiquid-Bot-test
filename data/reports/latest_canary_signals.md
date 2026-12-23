# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T11:52:38.430415+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0548` n `13`; crypto_alt avg `-0.0755` n `240`; crypto_major avg `-0.0199` n `8`; equity avg `-0.0282` n `188`; fx avg `0.0067` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0231` n `21`; unknown avg `0.7075` n `1374`
- 1h: commodity avg `-0.0348` n `13`; crypto_alt avg `0.0275` n `240`; crypto_major avg `-0.0825` n `8`; equity avg `-0.1981` n `188`; fx avg `-0.0106` n `6`; index avg `-0.0201` n `27`; metal avg `-0.0214` n `21`; unknown avg `0.6084` n `1358`
- 4h: commodity avg `-0.1975` n `13`; crypto_alt avg `-0.0374` n `240`; crypto_major avg `-0.4026` n `8`; equity avg `-0.1418` n `188`; fx avg `-0.0178` n `6`; index avg `-0.0119` n `27`; metal avg `0.0474` n `21`; unknown avg `0.486` n `1304`
- 24h: commodity avg `-0.5185` n `13`; crypto_alt avg `1.4129` n `240`; crypto_major avg `2.264` n `8`; equity avg `-0.0615` n `188`; fx avg `-0.0564` n `6`; index avg `0.0916` n `27`; metal avg `0.2334` n `21`; unknown avg `4.099` n `1120`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0525`, n `668`, weak_sample_signal
