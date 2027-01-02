# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T20:07:28.348799+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.13` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0286` n `13`; crypto_alt avg `0.1415` n `240`; crypto_major avg `0.2068` n `8`; equity avg `0.0656` n `212`; fx avg `-0.0034` n `6`; index avg `0.011` n `27`; metal avg `0.0034` n `21`; unknown avg `1.8634` n `1516`
- 1h: commodity avg `0.1223` n `13`; crypto_alt avg `0.099` n `240`; crypto_major avg `0.1756` n `8`; equity avg `0.0812` n `212`; fx avg `-0.0007` n `6`; index avg `0.033` n `27`; metal avg `0.0068` n `21`; unknown avg `10.328` n `1512`
- 4h: commodity avg `-0.4018` n `13`; crypto_alt avg `0.8275` n `240`; crypto_major avg `0.5837` n `8`; equity avg `0.2649` n `212`; fx avg `0.0015` n `6`; index avg `0.0402` n `27`; metal avg `-0.0152` n `21`; unknown avg `6.6497` n `1438`
- 24h: commodity avg `2.3288` n `13`; crypto_alt avg `-4.41` n `240`; crypto_major avg `-4.0609` n `8`; equity avg `-2.1334` n `212`; fx avg `-0.0592` n `6`; index avg `-0.2997` n `27`; metal avg `-0.2319` n `21`; unknown avg `159.0572` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2317`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1731`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1428`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.141`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
