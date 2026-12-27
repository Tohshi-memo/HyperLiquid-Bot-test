# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T17:07:30.229222+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0376` n `13`; crypto_alt avg `0.0459` n `240`; crypto_major avg `0.0765` n `8`; equity avg `-0.0111` n `206`; fx avg `0.0035` n `6`; index avg `0.0035` n `27`; metal avg `0.004` n `21`; unknown avg `0.0018` n `1345`
- 1h: commodity avg `-0.0258` n `13`; crypto_alt avg `-0.1869` n `240`; crypto_major avg `-0.0728` n `8`; equity avg `-0.0473` n `206`; fx avg `0.0074` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0109` n `21`; unknown avg `144.1139` n `1335`
- 4h: commodity avg `-0.0289` n `13`; crypto_alt avg `-0.126` n `240`; crypto_major avg `0.0871` n `8`; equity avg `-0.0097` n `206`; fx avg `-0.0153` n `6`; index avg `0.0032` n `27`; metal avg `0.0357` n `21`; unknown avg `147.2526` n `1315`
- 24h: commodity avg `-0.0736` n `13`; crypto_alt avg `0.2082` n `240`; crypto_major avg `0.2543` n `8`; equity avg `0.4619` n `206`; fx avg `-0.0359` n `6`; index avg `0.0223` n `27`; metal avg `0.0764` n `21`; unknown avg `189.9828` n `1043`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
