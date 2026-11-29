# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T04:37:29.227211+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `74.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `0.0066` n `239`; crypto_major avg `-0.1185` n `8`; equity avg `-0.0142` n `168`; fx avg `0.0` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0011` n `20`; unknown avg `0.222` n `1262`
- 1h: commodity avg `0.0053` n `13`; crypto_alt avg `0.0256` n `239`; crypto_major avg `-0.1157` n `8`; equity avg `0.0486` n `168`; fx avg `-0.0056` n `6`; index avg `0.0017` n `27`; metal avg `0.0131` n `20`; unknown avg `1.3466` n `1254`
- 4h: commodity avg `-0.1785` n `13`; crypto_alt avg `-0.112` n `239`; crypto_major avg `-0.1078` n `8`; equity avg `0.3844` n `168`; fx avg `0.0002` n `6`; index avg `0.0371` n `27`; metal avg `0.021` n `20`; unknown avg `0.8672` n `1246`
- 24h: commodity avg `0.0927` n `13`; crypto_alt avg `-2.8996` n `239`; crypto_major avg `-1.5057` n `8`; equity avg `0.1099` n `168`; fx avg `-0.0064` n `6`; index avg `0.0085` n `27`; metal avg `0.0254` n `20`; unknown avg `0.5125` n `1057`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
