# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T22:07:32.803308+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.3507` n `240`; crypto_major avg `0.4113` n `8`; equity avg `0.0354` n `206`; fx avg `-0.0204` n `6`; index avg `-0.0027` n `27`; metal avg `0.0009` n `21`; unknown avg `0.234` n `1343`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `0.2386` n `240`; crypto_major avg `0.2556` n `8`; equity avg `0.1998` n `206`; fx avg `-0.0067` n `6`; index avg `0.0301` n `27`; metal avg `-0.0233` n `21`; unknown avg `13.0958` n `1345`
- 4h: commodity avg `-0.0241` n `13`; crypto_alt avg `-0.8394` n `240`; crypto_major avg `-0.6262` n `8`; equity avg `0.0511` n `206`; fx avg `0.0047` n `6`; index avg `0.0362` n `27`; metal avg `-0.0255` n `21`; unknown avg `2.4426` n `1217`
- 24h: commodity avg `-0.0869` n `13`; crypto_alt avg `-0.2574` n `240`; crypto_major avg `0.294` n `8`; equity avg `0.32` n `206`; fx avg `-0.028` n `6`; index avg `0.0479` n `27`; metal avg `0.0729` n `21`; unknown avg `167.2241` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
