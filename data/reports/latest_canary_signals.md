# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T14:52:37.701015+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0` n `13`; crypto_alt avg `-0.0788` n `240`; crypto_major avg `-0.0411` n `8`; equity avg `-0.007` n `169`; fx avg `0.0065` n `6`; index avg `0.0015` n `27`; metal avg `0.0028` n `21`; unknown avg `1.2349` n `1275`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.1435` n `240`; crypto_major avg `-0.0266` n `8`; equity avg `0.0154` n `169`; fx avg `0.0005` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0047` n `21`; unknown avg `1.7047` n `1259`
- 4h: commodity avg `0.0175` n `13`; crypto_alt avg `-0.0649` n `240`; crypto_major avg `0.307` n `8`; equity avg `0.0703` n `169`; fx avg `0.0137` n `6`; index avg `0.0032` n `27`; metal avg `0.0124` n `21`; unknown avg `598.2468` n `1220`
- 24h: commodity avg `0.0396` n `13`; crypto_alt avg `0.3413` n `240`; crypto_major avg `0.0024` n `8`; equity avg `0.1653` n `169`; fx avg `0.0117` n `6`; index avg `0.0086` n `27`; metal avg `0.0205` n `21`; unknown avg `314.8958` n `1099`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1517`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1485`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
