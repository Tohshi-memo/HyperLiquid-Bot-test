# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T19:37:34.573243+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.0067` n `240`; crypto_major avg `0.0134` n `8`; equity avg `-0.0336` n `206`; fx avg `0.0009` n `6`; index avg `0.0046` n `27`; metal avg `-0.0547` n `21`; unknown avg `0.6498` n `1369`
- 1h: commodity avg `0.0048` n `13`; crypto_alt avg `0.028` n `240`; crypto_major avg `0.1921` n `8`; equity avg `0.0475` n `206`; fx avg `0.0082` n `6`; index avg `0.0048` n `27`; metal avg `0.0656` n `21`; unknown avg `-0.171` n `1345`
- 4h: commodity avg `0.0044` n `13`; crypto_alt avg `0.1118` n `240`; crypto_major avg `0.6236` n `8`; equity avg `-0.0439` n `206`; fx avg `0.0187` n `6`; index avg `-0.0009` n `27`; metal avg `0.08` n `21`; unknown avg `152.3413` n `1311`
- 24h: commodity avg `-0.0602` n `13`; crypto_alt avg `0.3257` n `240`; crypto_major avg `0.8203` n `8`; equity avg `0.4865` n `206`; fx avg `-0.028` n `6`; index avg `0.0247` n `27`; metal avg `0.1691` n `21`; unknown avg `163.0484` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
