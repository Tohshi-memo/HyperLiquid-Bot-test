# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T17:22:30.150926+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2259` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.0747` n `240`; crypto_major avg `-0.015` n `8`; equity avg `0.0441` n `170`; fx avg `0.0` n `6`; index avg `0.0107` n `27`; metal avg `0.0009` n `21`; unknown avg `1.4245` n `1285`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `0.2727` n `240`; crypto_major avg `0.4304` n `8`; equity avg `0.0897` n `170`; fx avg `-0.0013` n `6`; index avg `0.0062` n `27`; metal avg `0.0101` n `21`; unknown avg `0.3928` n `1245`
- 4h: commodity avg `-0.0049` n `13`; crypto_alt avg `-0.9366` n `240`; crypto_major avg `-1.2257` n `8`; equity avg `-0.1304` n `170`; fx avg `0.0155` n `6`; index avg `0.0002` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.5569` n `1231`
- 24h: commodity avg `0.0556` n `13`; crypto_alt avg `-0.956` n `240`; crypto_major avg `-0.3189` n `8`; equity avg `-0.4636` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0148` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.3553` n `976`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
