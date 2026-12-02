# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T00:52:24.404072+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3936` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `0.1106` n `240`; crypto_major avg `-0.0546` n `8`; equity avg `0.0898` n `168`; fx avg `0.003` n `6`; index avg `0.0195` n `27`; metal avg `-0.0276` n `21`; unknown avg `0.1297` n `1266`
- 1h: commodity avg `0.0001` n `13`; crypto_alt avg `-0.1952` n `240`; crypto_major avg `-0.1865` n `8`; equity avg `0.4048` n `168`; fx avg `-0.0081` n `6`; index avg `0.1046` n `27`; metal avg `-0.1164` n `21`; unknown avg `151.1085` n `1252`
- 4h: commodity avg `-0.0036` n `13`; crypto_alt avg `-1.3275` n `240`; crypto_major avg `-1.3488` n `8`; equity avg `-0.6067` n `168`; fx avg `-0.0279` n `6`; index avg `0.0448` n `27`; metal avg `-0.2521` n `21`; unknown avg `172.2269` n `1196`
- 24h: commodity avg `1.2375` n `13`; crypto_alt avg `0.3471` n `240`; crypto_major avg `0.2573` n `8`; equity avg `2.1215` n `168`; fx avg `0.0802` n `6`; index avg `0.3154` n `27`; metal avg `-0.0541` n `21`; unknown avg `1.0015` n `1102`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0524`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0519`, n `668`, weak_sample_signal
